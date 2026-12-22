---
title: "When SIGHUP Won't Rebind snmpd, DMI Guards for kexec, and Four Upstream Router Bugs"
published: false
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
description: "Four sharp engineering stories from the past 24 hours: why SIGHUP leaves net-snmp stuck on 127.0.0.1 across A/B switches, gating kexec warmboots on server DMI hardware, four protocol and parser fixes sent upstream to vllm-project/semantic-router, plus opt-in UKI eBPF sensors and CodeQL AlertSuppression packs."
---

A daemon that reads your brand-new config file, smiles politely at `SIGHUP`, and refuses to rebind its listening socket is a special kind of systems comedy.

That bug anchored a surprisingly fun 24 hours—alongside teaching an auto-updater to fear old ProLiant BIOS screens, sending four bite-sized fixes upstream to vLLM's Semantic Router, squeezing an eBPF sensor onto a diskless kernel image, and discovering why GitHub's Default CodeQL setup quietly ignores suppression comments.

![Overview of four stories: snmpd SIGHUP loopback retention, DMI-gated kexec auto-updates, four upstream vLLM Semantic Router fixes, and opt-in UKI eBPF sensors with CodeQL AlertSuppression packs](/img/2026-12-22-systems-engineering-pulse.svg)

---

## 1. When `SIGHUP` Leaves `snmpd` Trapped on `127.0.0.1`

After an A/B firewall appliance rebooted into a fresh release in [`axonwall/axonwall`](https://github.com/axonwall/axonwall), SNMP polling died cold. The daemon was running, the compiled `/etc/snmp/snmpd.conf` was completely right—and yet the socket sat stubbornly on **`127.0.0.1:161`**.

Three compounding defects teamed up to lock it there ([PR #349](https://github.com/axonwall/axonwall/pull/349)):

1. **`reload-or-restart` sends `SIGHUP`.** Debian's `snmpd` unit uses `SIGHUP` for `ExecReload`, and `net-snmp` does not rebind `agentAddress` sockets on `SIGHUP` (the upstream fix didn't land until `5.9.5.2`). Once it starts with the distro-default loopback config, no amount of reloading ever moves that socket.
2. **Boot-apply forgot SNMP.** After interfaces came up, boot-apply restarted DHCP, DNS, and WireGuard—but never `snmpd`.
3. **Unmirrored configs across A/B slots.** `/etc/snmp/snmpd.conf` and `/var/lib/snmp/snmpd.conf` lived outside the persistent state partition, so switching A/B slots booted the standby slot's stale or distro-default loopback config.

The fix does two simple things: **hard-restart** (never reload) `snmpd` on apply and boot-apply, and mirror both files (`0640` / `0600`) onto persistent storage—restoring at boot only when the live file is missing or unmanaged, so a live managed config always wins.

> **Takeaway:** "Reload" means wildly different things across daemons. If changing a bind address matters, verify the daemon actually rebinds sockets on `SIGHUP`—and mirror *every* config outside your state directory before A/B updates become routine.

---

## 2. Automatic `kexec` Warmboots—Unless DMI Says "ProLiant DL380"

Making A/B switches routine is the exact point of [PR #346](https://github.com/axonwall/axonwall/pull/346): automatic updates default **on**, polling every 4 hours (plus deterministic per-host jitter so the whole fleet doesn't stampede at once), staging into the standby A/B slot or ZFS Boot Environment with `bootlimit=3` fallback armed, and warmbooting via `kexec` to skip BIOS POST.

Of course, `kexec` skips POST—but it's still a reboot of a production firewall. So three safety gates sit in front of it:

- **DMI hardware gate:** Older rack servers like HP ProLiant DL380 boxes can stall at an *"F1 to continue"* BIOS screen on unattended reboots. Reading `/sys/class/dmi/id/product_name` forces them into **`stage-only`** unless an operator explicitly opts out.
- **Signed-`kexec` enforcement:** Auto warmboot refuses unsigned images unless `CONFIG_KEXEC_SIG_FORCE` or kernel lockdown is active (`AllowUnsignedKexec` defaults to `false`).
- **Health quorum & retry cap:** After reboot, the health quorum has to pass to confirm the release; three staging failures blacklist that version until a newer release ships.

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

Switching gears from kernel space to protocol glue, I sent four small, self-contained bug fixes upstream to [`vllm-project/semantic-router`](https://github.com/vllm-project/semantic-router):

- **Bold tags amputated DuckDuckGo snippets ([PR #9676](https://github.com/vllm-project/semantic-router/pull/9676)):** DuckDuckGo wraps every matching query term in `<b>...</b>`. The regex only allowed *adjacent* bold runs with nothing in between, fell through to a fallback pattern, and chopped `In <b>Go</b>, the "<b>regexp</b>" package` all the way down to **`"In"`**. Interleaving text with inline tags and replacing tags with `""` (not `" "`) keeps `<b>regexp</b>.Compile` intact as `regexp.Compile`.
- **Missing `created` timestamps broke strict SSE clients ([PR #9681](https://github.com/vllm-project/semantic-router/pull/9681)):** Chat clients served by Anthropic Messages or OpenAI Responses backends got chunks without a `created` field (or `"created": 0` on buffered replies), tripping strict typed decoders like Rust's `async-openai`. Now `pkg/protocolcodec` carries backend timestamps through every chunk, and `pkg/extproc` stamps Router time when a backend doesn't emit one.
- **Signed thinking blocks silently emptied Router Memory ([PR #9684](https://github.com/vllm-project/semantic-router/pull/9684)):** Conversations containing signed or redacted thinking blocks failed Chat encoding with `reasoning_signature` unsupported, causing the background memory job to fail open and store *nothing*. Adding `llmprotocol.DropSignedReasoning` strips signed and redacted blocks (and any now-empty messages) on internal extractor paths without relaxing client-facing signature checks.
- **Labelled domain rules missed `model_scores` ([PR #9675](https://github.com/vllm-project/semantic-router/pull/9675)):** A condition like `domain:stem:physics` or mixed-case `Domain:math` missed its score lookup and quietly routed to the first `modelRef`. Both parsers now normalize case and extract the actual domain name.

---

## 4. Two Clever Tricks: Diskless UKI eBPF Sensors and CodeQL Suppressions

### Sensor-on-UKI, Storage-on-Host
How do you run Ring-0 eBPF wire-flow capture on a zero-shell, diskless Unified Kernel Image (UKI) with bounded RAM? Make it an **opt-in build-time plugin** with a clean split:

- **Slim by default:** Omit `-tags threat_harvester` and the pure-Go (`CGO_ENABLED=0`) binary embeds **`0` bytes** of harvester bytecode.
- **Bounded when opted in:** Flip the plugin on (with `CONFIG_NET_CLS_ACT=y` and `CONFIG_NET_SCHED=y`) and `cilium/ebpf` TCX probes buffer into a **`4096`-slot drop-oldest ring** so bursts or hub disconnects can never OOM the initramfs.
- **Offload correlation:** Batched events stream over the existing mTLS WebSocket to the pairing host for correlation, PII scrubbing, and storage—no corpora ever touch UKI memory or local disk.

### Why Default CodeQL Ignored `// codeql[...]`
Over in [`Eluvixrouter/eluvix`](https://github.com/Eluvixrouter/eluvix), an allowlist-validated `argv` subprocess spawn kept failing CodeQL `js/command-line-injection` (blocking [PR #69](https://github.com/Eluvixrouter/eluvix/pull/69)) even with a documented in-source suppression comment.

The surprise: **GitHub's Default CodeQL setup doesn't include `AlertSuppression.ql`**, so every `// codeql[...]` comment is silently ignored. Switching to Advanced Setup ([PR #74](https://github.com/Eluvixrouter/eluvix/pull/74)) with explicit `AlertSuppression` query packs—and keeping `/language:<lang>` categories so existing alert history carries over—fixed it properly.

![Dark macro illustration of a glass routing prism splitting amber fragments into clean emerald beams beside a compact diskless module streaming emerald optical pulses into a solid storage vault](/img/2026-12-22-router-prism-and-uki-ring-sensor.jpg)

![Diagram with a 2x2 grid of the four upstream vLLM Semantic Router fixes above two cards for the opt-in diskless UKI eBPF sensor pipeline and CodeQL Advanced Setup with AlertSuppression packs](/img/2026-12-22-semantic-router-and-uki-sensor.svg)

---

## Quick Recap

| Story | What Went Wrong / Challenge | The Fix |
| :--- | :--- | :--- |
| **`snmpd` loopback trap** | `SIGHUP` ignored `agentAddress`; unmirrored A/B configs | Hard-restart `snmpd` on apply/boot + mirror `0640`/`0600` configs |
| **`kexec` auto-updates** | Unattended reboots can stall old servers at BIOS `F1` | DMI `stage-only` gate, signed-`kexec` check, `bootlimit=3` fallback |
| **`semantic-router` (4 PRs)** | Bold tags, missing `created`, signed thinking, rule labels | Fix regex, preserve timestamps, strip internal reasoning, parse case |
| **UKI eBPF & CodeQL** | No disk on UKIs; Default CodeQL ignored suppressions | Opt-in `-tags` 4096-ring mTLS sensor; Advanced CodeQL + packs |

## Three Rules to Keep

- **Test what "reload" actually does.** Never trust `SIGHUP` to rebind sockets or assume unmirrored `/etc` files survive an A/B switch.
- **Treat hardware quirks as policy.** A 4-line DMI check is cheaper than driving to a datacenter to press `F1`.
- **Fail silently nowhere.** Whether it's a swallowed `reasoning_signature` error or an ignored `// codeql[...]` comment, look for the layer quietly dropping your intent.
