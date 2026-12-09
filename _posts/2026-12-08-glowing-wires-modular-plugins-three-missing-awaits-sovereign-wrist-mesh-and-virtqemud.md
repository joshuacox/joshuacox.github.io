---
title: "Glowing Wires, Canonical Plugins, Three Missing Awaits, Sovereign Wrist-to-Mesh Voice, and the Silent ESP32S3 USB Trap"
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
  - virtualization
  - security
  - ai-agents
  - embedded
photo_url: /img/2026-12-08-glowing-wires-modular-plugins-banner.jpg
description: "A 24-hour systems-engineering dispatch: completing Batch 1 of Axonwall's single-source plugin.json registry across TypeScript symlinks and Go codegen (plus v0.18.2, a 925-line plugin spec, and a YAML block-scalar heredoc fix); shipping 4-tier live edge heat in the Eluvix routing editor while hunting down 3 missing awaits (Promise.ok === undefined) and CGNAT 198.18/15 DNS test traps behind 46 red tests; wiring a multi-tenant Wear OS voice stack onto Headscale meshes and Eluvix Switchyard with Headscale v0.29 route fixes; dissecting modular virtqemud Q35/sVirt migration pitfalls; and catching the XIAO_ESP32S3 CDCOnBoot=cdc LoRa bench gotcha."
---

Every modular architecture eventually hits the **day two reality check**: the moment your clean boundary meets an unawaited `Promise`, a heredoc sitting flush on column zero, a USB serial flag that silently defaults off, or an `sVirt` security driver that can't read a QEMU command-line injection.

Modularizing four firewall compilers into their own git submodule forces TypeScript `preserveSymlinks` and a standalone Go binary to share one canonical `plugin.json` without drifting apart. Making an AI router's SSRF validator `async` breaks callers that still test `.ok` on an unawaited `Promise` (`Promise.ok` is always `undefined`!). Wiring a standalone smartwatch voice client straight onto a self-hosted Headscale mesh turns an upstream API shift (`/api/v1/node`) into a multi-tenant routing puzzle. And flashing a brand-new LoRa receiver over USB can sit completely mute on `/dev/ttyACM0` simply because `CDCOnBoot` defaults disabled.

Over the past 24 hours across five systems-engineering tracks, the recurring theme was **crossing modularity boundaries cleanly—without losing static guarantees, live observability, or boot-time visibility**.

![24-Hour Systems Engineering Pulse for Dec 7 to Dec 8, 2026 covering Axonwall's canonical plugin.json registry, Eluvix 4-tier live wire heat and 3 missing awaits, WatchTalk/VoxNexus/DeckNexus sovereign wrist-to-mesh voice, modular virtqemud Q35/sVirt migration, and XIAO_ESP32S3 LoRa RF debugging](/img/2026-12-08-systems-pulse-radar.svg)

---

## 1. Single-Source `plugin.json` Registry, `v0.18.2` Hardening & the YAML Heredoc Trap

Over in **`axonwall/axonwall`**, **`axonwall/plugins`**, and **`axonwall/example_plugins`**, Batch 0 (`PR #263`) and Batch 1 (`PRs #264–#268`) turned hardcoded TypeScript and Go plugin definitions into a **single-source `plugin.json` registry**—alongside cutting **`v0.18.2` (`991a3ea8`)**, landing `PR #262`'s security audit follow-ups minutes after the tag, and publishing a **925-line custom plugin `SPEC.md`** paired with a **568-line catalog validator (`validate-catalog.mjs`)**.

![Isometric cutaway illustration of dark obsidian network conduits glowing from crimson and amber to white-hot energy converging into a core router node surrounded by interlocking modular glowing plugin cubes docking onto a ring bus](/img/2026-12-08-live-wire-heat-plugin-forge.jpg)

### How One `plugin.json` Feeds Both TypeScript and a Standalone Go Binary (`d86fcb59`)

Previously, adding or updating a plugin meant duplicating metadata across TS registries, Go definitions, and an external drift-checking script (`check-sync.mjs`). Migrating `reverse-proxy-waf`, `caching-proxy`, `netboot-pxe`, and `mail-gateway` into the external `axonwall/plugins` submodule deleted both literal tables (`+408 / -626` in `PR #268`) using two complementary mechanisms:

- **TypeScript (`@axonwall/lib`):** `catalog/<id>.json` and `compile/<id>/` are checked-in symlinks pointing into the `plugins` submodule. Because `tsc` resolves types with `preserveSymlinks`, `../../schemas/index.js` imports inside plugin compilers keep resolving against the parent workspace while `PluginManifestSchema` validates every manifest at module load and `tsc --build` emits the JSON cleanly into `dist/`.
- **Go Daemon (`axonwalld`):** A compiled appliance daemon ships without a git checkout on disk, so reading submodule paths at runtime wasn't an option. Instead, `go generate ./engine/` runs `generate-plugin-manifests` to embed the canonical `plugin.json` payloads into `plugin_manifests_generated.go`, where startup code still runs `parsePluginManifest()` + fail-closed SHA-256 verification.
- **CI Cross-Repo Safety:** Because `plugins` is a submodule checkout, missing `submodules: recursive` in `dm9-sim.yml` (`5e4e3647`) immediately tripped `TS2307` until both checkout steps pulled submodules recursively. But that fix only made CI *attempt* the fetch: the SHA-256 `plugins` head, truncated to 40 characters in the SHA-1 monorepo's gitlink, still isn't a fetchable ref — so `PR #268` merged with both CI jobs red on the checkout step. The same evening, the submodule was re-pointed at the SHA-1 `plugins` main (`17f3097c`, `5ed916e`); that commit's ISO run failed at startup, but the next commit's full ISO build (`9ac0f791`) went green in 48m57s. The D-M9 updater sims haven't re-run since the re-point, so their state on current `main` is still unverified — and whether to keep the submodule now that it points at a SHA-1 ref, or vendor the plugins instead, remains the open call.
- **The Heredoc Trap:** Meanwhile, in `build-iso.yml` (`9ac0f791`), an unindented `cat <<EOF` heredoc sitting inside a YAML `run: |` block scalar broke YAML indentation until swapped for an indented `printf '%s\n'` pipeline:

```yaml
# Inside a YAML block scalar (`run: |`), an unindented EOF delimiter breaks parsing;
# an indented printf pipeline preserves exact YAML structure while emitting clean sources:
printf '%s\n' \
  "deb [signed-by=/usr/share/keyrings/ubuntu-archive-keyring.gpg] https://snapshot.ubuntu.com/ubuntu/${SNAP_TS} noble main restricted universe multiverse" \
  "deb [signed-by=/usr/share/keyrings/ubuntu-archive-keyring.gpg] https://snapshot.ubuntu.com/ubuntu/${SNAP_TS} noble-updates main restricted universe multiverse" \
  > "$SNAP_SOURCES"
```

Rounding out the release: **`v0.18.2` (`991a3ea8`)** actually shipped the offline docs-bundle fixes (`020de73a`, `d07725bc`), the multi-DC Headscale mesh UI (`a42538e2`), the `node:test` serialization fix (`7b046a81`), and an `axonwall.com` submodule bump — while **`PR #262`** merged minutes *after* the tag was cut, landing password-history enforcement (`#192`), v1 backup re-encryption (`#196`), and Noble `snapshot.ubuntu.com` exact apt pinning (`#226`). Two more same-evening `main` commits sit outside both the release and the PR: K3s `MEMLOCK` + ZFS runtime offload (`f9bb8576`) and NAS `targetctl`, `frr-pythontools`, Rosenpass `sha256`, and Unbound `resolv.conf` hardening (`d054d7c6`, which also touched `SECURITY.md`).

---

## 2. Live Wire Heat (`PR #60`) & the 3 Missing `await`s Behind 46 Red Tests (`PR #61`)

Over in **`Eluvixrouter/eluvix`**, **`PR #60` (`+576 / -60`)** brought real-time visual physics to the Visual Node Routing Editor: wires now heat up and glow smoothly as traffic streams toward busy upstreams, without mutating underlying React Flow state (`edge-heat.test.ts`: **24/24 pass**).

| Heat Level | Trigger Window | Stroke Color | Stroke Width | Outer Glow | Behavior Notes |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **1 — Warm Red** | `≥ 1` request | `#ef4444` | `2.5 px` | `4 px` | Feeds hot upstream; upstream hop glows full, 1-hop-back wire glows 1 level cooler. |
| **2 — Orange** | `≥ 4` requests (or `≥ 10%` hit share) | `#f97316` | `3.5 px` | `8 px` | Share escalation requires `requests ≥ 4` so 1-request windows never spike falsely. |
| **3 — Amber** | `≥ 10` requests (or `≥ 25%` hit share) | `#fbbf24` | `4.5 px` | `12 px` | Age decay drops one level after `> 30 s` idle and resets cold after `> 60 s`. |
| **4 — White-Hot** | `≥ 20` requests (or `≥ 50%` hit share) | `#ffffff` | `6.0 px` | `16 px` | Pure overlay (`displayedEdges`) composed *under* interactive simulation previews. |

![Dual-panel technical diagram comparing Eluvix's 4-tier live thermal wire ramp and PR #61 missing-await plus CGNAT DNS fixes on the left with Axonwall's TypeScript symlink and Go go-generate single-source plugin.json registry on the right](/img/2026-12-08-wire-heat-and-plugin-registry.svg)

### Post-Merge Detective Work (`PR #61`, `+118 / -52` across 18 Files)

Right after PR #59's security audit fixes merged, `main` went red with **41 failing `router-core` tests, 5 failing Next.js tests, and a broken production typecheck**. Diagnosing every single failure uncovered two classic JavaScript/SSRF refactoring bugs—without weakening a single assertion:

1. **Three Missing `await`s (`Promise.ok === undefined`):** Making `validateUpstreamHttpEndpoint()` asynchronous (to run DNS-aware SSRF checks) broke three callers that omitted `await`. Checking `res.ok` on a raw `Promise` silently evaluated `undefined` (always falsy!), producing **two real production bugs**: `/api/v1/evals/run` refused *every* `configOverride` with `ssrf_blocked: undefined`, and `/api/v1/paperclip/health` rejected *every* base URL with HTTP `403`, while `multica-harness.test.ts` passed an unawaited `Promise<MulticaResolvedConfig>` directly into the harness.
2. **Example Hostname Fixtures vs. CGNAT `198.18.0.0/15` DNS:** Roughly 25 unit tests used dummy hostnames like `api.openai.com` or `*.local`. Because the sandbox DNS resolver answers `198.18/15` (benchmarking CGNAT space) for unroutable names, the newly active DNS guard rightly rejected them before mocked `fetch()` handlers ever ran. Switching external fixtures to explicit IP literals (`93.184.216.34` for external cloud endpoints, `127.0.0.1` for local ones) turned all **41 + 5** suites and the Next.js build back green.

The same day also bundled a **progressive-disclosure Antigravity skill** (`8555d58`) into the repo's plugin tree (`plugins/eluvix/skills/eluvix/`).

---

## 3. Sovereign Wrist-to-Mesh Voice: `WatchTalk`, `VoxNexus` & `DeckNexus`

A major cross-repo sprint connected **`Tekromancy/watchtalk`** (`server v0.7.0` + `wearos v0.2.0`), **`Tekromancy/voxnexus`**, and **`DeckNexus/decknexus`** into an end-to-end **sovereign, multi-tenant, wrist-to-mesh voice AI stack** with zero third-party tunnel dependencies:

![Isometric cutaway illustration of a dark glass sovereign voice relay where a glowing watch disc beams turquoise acoustic rings through a geometric mesh sphere into a multi-chamber obsidian server core beside a golden cryptographic key and copper radio coil](/img/2026-12-08-wrist-to-mesh-sovereign-voice.jpg)

- **Standalone Wear OS (`wearos v0.2.0`) & Full-Duplex Barge-In:** Built in Kotlin for direct watch-to-server streaming over `pcm_s16le` and `20 ms opus` with hardware Acoustic Echo Cancellation (`VOICE_COMMUNICATION`), instant `playback.clear` barge-in, Android Keystore credential storage, an on-watch Switchyard routing tier selector (`auto`, `fast-local`, `code-specialist`, `heavy-reasoning`, `frontier-verified`), and live `Local · $0.00` vs. `Cloud · <model>` status badges driven by `agent.route` wire events.
- **Multi-Tenant Server + Sovereign Eluvix Pipeline (`server v0.7.0`):** `watchtalk_server/tenants.py` isolates each user's settings, Eluvix keys, chats, voicemails, recordings, and check-ins behind SHA-256 hashed Watch device tokens, while `watchtalk_server/eluvix.py` pipes STT, `soxr` `24 kHz` TTS, and streaming LangChain completions through Eluvix Switchyard (`x-eluvix-session` `PrefixRadixTree` KV affinity + `/api/v1/memory` episodic sync).
- **1-Step Mesh Pairing & Headscale `v0.29` Route Fixes (`VoxNexus` + `DeckNexus`):** `VoxNexus` adds a 6-character one-time pairing portal (`POST /pair`) that provisions both Headscale mesh (`100.64.0.0/10`) and split-horizon WAN routes onto the watch in a single tap. Meanwhile, **`DeckNexus/decknexus`** (`32181ee`, `4d2c7d7`) added per-device quarantine/block controls, an admin fleet view, and updated Headscale route inspection to read from `/api/v1/node` for **Headscale `v0.29`** compatibility with strict `403` and empty-user guards.

![Dual-panel diagram showing the 4-layer WatchTalk, VoxNexus, DeckNexus, and Eluvix Switchyard voice mesh stack on the left, and modular virtqemud Q35/sVirt invariants plus the XIAO_ESP32S3 CDCOnBoot LoRa RF bench fix on the right](/img/2026-12-08-voice-mesh-virtqemud-lora.svg)

---

## 4. Modular `virtqemud` Migration Deep Dive (`Tekromancy/blog` `21784d3`)

Following up on Axonwall's four-phase `libvirt` migration, a deep-dive in **`Tekromancy/blog`** that went live Dec 7 (`21784d3`) validated every edge case of migrating raw KVM/QEMU fleets onto split modular **`virtqemud`** against `libvirt 12.8.0`'s RelaxNG `domain.rng` schema (`virt-xml-validate`):

1. **Never Inject `-fw_cfg` via `<qemu:commandline>`:** Custom argv taints the domain (`VIR_DOMAIN_TAINT_CUSTOM_ARGV`) and blinds `virSecurityManagerSetAllLabel()`, causing AppArmor (`virt-aa-helper`) and SELinux (`svirt_t`) to block QEMU with **`EACCES`**. Native **`<sysinfo type='fwcfg'>`** passes schema validation cleanly so `sVirt` labels the staged bootstrap files automatically:

```xml
<!-- Schema-native fw_cfg passes AppArmor/SELinux sVirt labeling cleanly: -->
<sysinfo type='fwcfg'>
  <entry name='opt/example/bootstrap' file='/var/lib/libvirt/fwcfg/edge-uki-01.json'/>
</sysinfo>
```

2. **Freeze `pc-q35` PCIe Root-Port Buses:** Auto-allocated PCIe slots shift when you later add `virtio-rng` or a serial port, causing guest `udev` `net_id` to rename `enp1s0` to `enp2s0` and break interface-pinned `nftables` rules. Pinning explicit root-port bus addresses keeps guest NIC names invariant.
3. **Router Data-Plane & Quiesce Rules:** Clamp `vhost` `queues <= vcpu` as a rule — extra queue pairs sit idle (the guest activates one pair per online CPU) while burning MSI-X vectors and host tap queues — bind `io_uring` + dedicated `iothreads` with `cache='none'`, disable `<memballoon model='none'/>` so host pressure never reclaims `nf_conntrack` pages, preserve `VARS.fd`, and poll `/proc/<pid>` until the legacy QEMU PID exits before `virsh start` touches `virtlockd` locks.

---

## 5. Embedded Field Note: `XIAO_ESP32S3` + `Wio-SX1262` LoRa RX & the Silent `CDCOnBoot` Trap

Finally, a quick hardware bench session bringing up a **Seeed XIAO ESP32S3** paired with a **Wio-SX1262** LoRa transceiver (`RadioLib`, targeting `915 MHz` ISM / regional `910.525 MHz`, `62.5 kHz` bandwidth, `SF7`, `CR 4/5`) delivered an instant reminder about modern USB-native microcontrollers:

- **The Silent `/dev/ttyACM0` Trap:** On `XIAO_ESP32S3`, Arduino's board config defaults **`CDCOnBoot` to disabled**. A sketch compiles, uploads cleanly over USB, and runs normally on silicon—yet prints **zero bytes** over `/dev/ttyACM0` until you pass **`CDCOnBoot=cdc`** at compile time so `Serial` routes over the native USB CDC interface.
- **Pair `setup()` Banners With a `loop()` Heartbeat:** Because `arduino-cli monitor` attaches after the bootloader resets and `setup()` has already executed, adding a lightweight 5-second `loop()` heartbeat confirms `SX1262` initialization status cleanly even when no RF packets arrive during a short listen window.

---

## The Takeaway: Five Rules for Modular Systems That Survive Contact

1. **Let one manifest rule every language boundary:** Symlink `plugin.json` into TypeScript build outputs (`preserveSymlinks`) and compile it via `go generate` into standalone Go binaries—deleting duplicate literals rather than maintaining sync scripts.
2. **Never trust a `Promise` in a truthiness check:** Changing a validator from sync to `async` demands auditing every caller for `await`—otherwise `Promise.ok` fails silently (`undefined`) and turns valid loopback requests into `403`s.
3. **Upgrade upstream APIs cleanly across mesh boundaries:** Headscale `v0.29` node route lookups, one-step 6-char Wear OS pairing, and per-tenant `elx_` isolation turn wearable voice agents into self-hosted mesh citizens without SaaS tunnels.
4. **Stay inside your hypervisor's schema (`domain.rng`):** Use native `<sysinfo type='fwcfg'>`, fixed `pc-q35` buses, and a `/proc/<pid>` quiesce barrier so `sVirt` labels files and `virtlockd` never sees dual writers.
5. **Check USB CDC flags before blaming the RF frontend:** On `XIAO_ESP32S3`, `CDCOnBoot=cdc` and a `loop()` heartbeat turn a baffling silent serial port into clean hardware telemetry.
