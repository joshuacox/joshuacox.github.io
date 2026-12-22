---
title: "When SIGHUP Won't Rebind snmpd, DMI Guards for kexec, and Four Upstream Router Bugs"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - networking
  - ebpf
  - ai-engineering
  - go
  - security
photo_url: /img/2026-12-22-sighup-kexec-router-uki-banner.jpg
description: "Four sharp engineering stories from the past 24 hours: why SIGHUP leaves net-snmp stuck on 127.0.0.1 across A/B switches, gating kexec warmboots on server DMI hardware, four protocol and parser fixes sent upstream to vllm-project/semantic-router, plus a VM-proven UKI eBPF capture and CodeQL AlertSuppression packs."
---

A daemon that reads your brand-new config file, smiles politely at `SIGHUP`, and refuses to rebind its listening socket is a special kind of systems comedy.

That bug anchored a surprisingly fun 24 hours—alongside teaching an auto-updater to fear old ProLiant BIOS screens, sending four bite-sized fixes upstream to vLLM's Semantic Router, proving eBPF wire-flow capture on a Unified Kernel Image host in a VM, and discovering why GitHub's Default CodeQL setup quietly ignores suppression comments.

![Overview of four stories: snmpd SIGHUP loopback retention, DMI-gated kexec auto-updates, four upstream vLLM Semantic Router fixes, and VM-proven UKI eBPF capture with CodeQL AlertSuppression packs](/img/2026-12-22-systems-engineering-pulse.svg)

---

## 1. When `SIGHUP` Leaves `snmpd` Trapped on `127.0.0.1`

After an A/B firewall appliance rebooted into a fresh release in [`axonwall/axonwall`](https://github.com/axonwall/axonwall), SNMP polling died cold. The daemon was running, the compiled `/etc/snmp/snmpd.conf` was completely right—and yet the socket sat stubbornly on **`127.0.0.1:161`**.

Three compounding defects teamed up to lock it there (fix merged in [PR #349](https://github.com/axonwall/axonwall/pull/349), `1fb0f54`):

1. **`reload-or-restart` sends `SIGHUP`.** Debian's `snmpd` unit uses `SIGHUP` for `ExecReload`, and `net-snmp` does not rebind `agentAddress` sockets on `SIGHUP` (upstream only fixed SIGHUP handling for agent-port changes in `5.9.5`). Once it starts with the distro-default loopback config, no amount of reloading ever moves that socket.
2. **Boot-apply forgot SNMP.** After interfaces came up, boot-apply restarted DHCP, DNS, and WireGuard—but never `snmpd`.
3. **Unmirrored configs across A/B slots.** `/etc/snmp/snmpd.conf` and `/var/lib/snmp/snmpd.conf` lived outside the persistent state partition, so switching A/B slots booted the standby slot's stale or distro-default loopback config.

The fix does two simple things: **hard-restart** (never reload) `snmpd` on apply and boot-apply, and mirror both files (`0640` / `0600`) onto persistent storage—restoring at boot only when the live file is missing or unmanaged, so a live managed config always wins. The fix is merged but not yet in a bootstrap release, and the live-host heal is still unverified—merged is not the same as healed.

> **Takeaway:** "Reload" means wildly different things across daemons. If changing a bind address matters, verify the daemon actually rebinds sockets on `SIGHUP`—and mirror *every* config outside your state directory before A/B updates become routine.

---

## 2. Automatic `kexec` Warmboots—Unless DMI Says "ProLiant DL380"

Making A/B switches routine is the exact point of [PR #346](https://github.com/axonwall/axonwall/pull/346) (merged, `1795d0b`): automatic updates default **on**, polling every 4 hours (plus deterministic per-host jitter so the whole fleet doesn't stampede at once), staging into the standby A/B slot or ZFS Boot Environment with `bootlimit=3` fallback armed, and warmbooting via `kexec` to skip BIOS POST.

Of course, `kexec` skips POST—but it's still a reboot of a production firewall. So three safety gates sit in front of it:

- **DMI hardware gate:** Older rack servers like HP ProLiant DL380 boxes can stall at an *"F1 to continue"* BIOS screen on unattended reboots. Reading `/sys/class/dmi/id/product_name` forces them into **`stage-only`** unless an operator explicitly opts out.
- **Signed-`kexec` enforcement:** Auto warmboot refuses unsigned images unless `CONFIG_KEXEC_SIG_FORCE` or kernel lockdown is active (`AllowUnsignedKexec` defaults to `false`).
- **Health quorum & retry cap:** After reboot, the health quorum has to pass to confirm the release; three staging failures blacklist that version until a newer release ships (or an operator toggles the setting, resetting the failure state). Honest caveat: there is no live warmboot proof yet—the policy is merged, the first real `kexec` switch is still ahead.

```go
func rebootRequiresOnSiteHardware(productName string) bool {
	p := strings.ToLower(productName)
	return strings.Contains(p, "dl380") || strings.Contains(p, "proliant dl")
}
```

![Dark isometric cutaway illustration comparing an amber energy loop trapped on an internal loopback port against dual titanium A/B firmware modules bridged by a glowing cyan optical bypass arc](/img/2026-12-22-snmp-loopback-and-kexec-bridge.jpg)

![Side-by-side diagram showing the three snmpd loopback defects and fix on the left, and the jittered A/B auto-update pipeline with DMI ProLiant DL380 gating and signed kexec warmboot on the right](/img/2026-12-22-snmp-sighup-and-kexec-dmi.svg)

---

## 3. Four Surgical Bug Fixes Sent Upstream to vLLM's Semantic Router

Switching gears from kernel space to protocol glue, I sent four small, self-contained bug fixes upstream to [`vllm-project/semantic-router`](https://github.com/vllm-project/semantic-router). All four are open and code-green, awaiting maintainer acceptance of their issues plus review—sent, not merged:

- **Bold tags amputated DuckDuckGo snippets ([PR #9676](https://github.com/vllm-project/semantic-router/pull/9676)):** DuckDuckGo wraps every matching query term in `<b>...</b>`. The regex only allowed *adjacent* bold runs with nothing in between, fell through to a fallback pattern, and chopped `In <b>Go</b>, the "<b>regexp</b>" package` all the way down to **`"In"`**. Interleaving text with inline tags and replacing tags with `""` (not `" "`) keeps `<b>regexp</b>.Compile` intact as `regexp.Compile`.
- **Missing `created` timestamps broke strict SSE clients ([PR #9681](https://github.com/vllm-project/semantic-router/pull/9681)):** Chat clients served by Anthropic Messages or OpenAI Responses backends got chunks without a `created` field (or `"created": 0` on buffered replies), tripping strict typed decoders like Rust's `async-openai`. Now `pkg/protocolcodec` carries backend timestamps through every chunk, and `pkg/extproc` stamps Router time when a backend doesn't emit one.
- **Signed thinking blocks silently emptied Router Memory ([PR #9684](https://github.com/vllm-project/semantic-router/pull/9684)):** Conversations containing signed or redacted thinking blocks failed Chat encoding with `reasoning_signature` unsupported, causing the background memory job to fail open and store *nothing*. Adding `llmprotocol.DropSignedReasoning` strips signed and redacted blocks (and any now-empty messages) on internal extractor paths without relaxing client-facing signature checks.
- **Labelled domain rules missed `model_scores` ([PR #9675](https://github.com/vllm-project/semantic-router/pull/9675)):** A condition like `domain:stem:physics` or mixed-case `Domain:math` missed its score lookup and quietly routed to the first `modelRef`. A single shared parser now normalizes case and extracts the actual domain name for both call sites, deleting the duplicated logic.

---

## 4. Two Clever Tricks: UKI eBPF Capture and CodeQL Suppressions

### eBPF Capture on a UKI Host, Proven in a VM
Can the eBPF wire-flow capture that normally runs on a full install survive on a Unified Kernel Image (UKI) host—one signed-ish blob of kernel, initramfs, and cmdline, with no conventional root filesystem to lean on? Yesterday's answer, in a VM: yes, with asterisks.

- **What worked:** BTF was present in the image, the TCX probes attached to the VM's network interface, and capture produced **18 episodes (3 silver, 15 benign) with 0 drops**, persisting its corpus onto the persistent bind mount rather than evaporating with the RAM-backed root.
- **What is not proven yet:** this is VM evidence only. The work is local and unpushed, the image is unsigned, the modules tarball is not in the rootfs, the full daemon/cluster stack is not baked in, and bare-metal NIC and storage driver probing on the target server hardware remains untested.

That split—capture proven, packaging and bare metal still open—is exactly the kind of result worth writing down before enthusiasm outruns the evidence.

### Why Default CodeQL Ignored `// codeql[...]`
Over in [`Eluvixrouter/eluvix`](https://github.com/Eluvixrouter/eluvix), an allowlist-validated `argv` subprocess spawn kept failing CodeQL `js/command-line-injection` (blocking [PR #69](https://github.com/Eluvixrouter/eluvix/pull/69)) even with a documented in-source suppression comment.

The surprise: **GitHub's Default CodeQL setup doesn't include `AlertSuppression.ql`**, so every `// codeql[...]` comment is silently ignored. Switching to Advanced Setup ([PR #74](https://github.com/Eluvixrouter/eluvix/pull/74), merged) with explicit `AlertSuppression` query packs for the languages that have one—and keeping `/language:<lang>` categories so existing alert history carries over—fixed it properly, and the previously blocked PR #69 merged the same evening.

![Dark macro illustration of a glass routing prism splitting amber fragments into clean emerald beams beside a compact module streaming emerald optical pulses into a solid storage vault](/img/2026-12-22-router-prism-and-uki-ring-sensor.jpg)

![Diagram with a 2x2 grid of the four upstream vLLM Semantic Router fixes above two cards for the VM-proven UKI eBPF capture and CodeQL Advanced Setup with AlertSuppression packs](/img/2026-12-22-semantic-router-and-uki-sensor.svg)

---

## Quick Recap

| Story | What Went Wrong / Challenge | The Fix |
| :--- | :--- | :--- |
| **`snmpd` loopback trap** | `SIGHUP` ignored `agentAddress`; unmirrored A/B configs | Hard-restart `snmpd` on apply/boot + mirror `0640`/`0600` configs |
| **`kexec` auto-updates** | Unattended reboots can stall old servers at BIOS `F1` | DMI `stage-only` gate, signed-`kexec` check, `bootlimit=3` fallback |
| **`semantic-router` (4 PRs)** | Bold tags, missing `created`, signed thinking, rule labels | Fix regex, preserve timestamps, strip internal reasoning, parse case |
| **UKI eBPF & CodeQL** | Capture on a UKI host unproven; Default CodeQL ignored suppressions | VM proof: TCX attached, 18 episodes, 0 drops; Advanced CodeQL + packs |

## Three Rules to Keep

- **Test what "reload" actually does.** Never trust `SIGHUP` to rebind sockets or assume unmirrored `/etc` files survive an A/B switch.
- **Treat hardware quirks as policy.** A 4-line DMI check is cheaper than driving to a datacenter to press `F1`.
- **Fail silently nowhere.** Whether it's a swallowed `reasoning_signature` error or an ignored `// codeql[...]` comment, look for the layer quietly dropping your intent.
