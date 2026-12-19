---
title: "Slow-Drip TLS vs. Retransmits, Retryable Fleet Revisions, Local LiteRT-LM & Antigravity Harnesses, and Four Layers of WireGuard Silence"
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
  - security
  - wireguard
  - ai-engineering
  - tls
photo_url: /img/2026-12-19-tls-reassembly-litert-wireguard-banner.jpg
description: "A 24-hour systems-engineering dispatch: untangling slow-drip TLS ClientHello reassembly versus segment retransmit deduplication, retryable failed fleet sync revisions, MCP key ownership, pre-Zod secret unmasking, and fail-closed hardening across Axonwall PR #334 and v0.23.7 (plus closing unverified PR #335); merging Eluvix Personas (PR #67) and local LiteRT-LM + Antigravity SDK harnesses (PR #68) alongside open Harness² work (PR #69); and walking through a four-layer site-to-site WireGuard + Edge NAT + nftables debugging ladder where ping succeeded while SSH silently timed out."
---

There are two kinds of packet bugs that age you ten years in an afternoon: the security deduper that eats a legitimate TLS handshake byte by byte, and the WireGuard tunnel that proudly replies to `ping` at `19 ms` while hanging `ssh` into oblivion.

Over the past 24 hours across [`axonwall/axonwall`](https://github.com/axonwall/axonwall) (**[PR #334](https://github.com/axonwall/axonwall/pull/334)** and **`v0.23.7`**), [`Eluvixrouter/eluvix`](https://github.com/Eluvixrouter/eluvix) (**[PR #67](https://github.com/Eluvixrouter/eluvix/pull/67)**, **[PR #68](https://github.com/Eluvixrouter/eluvix/pull/68)**, and open **[PR #69](https://github.com/Eluvixrouter/eluvix/pull/69)**), and a late-night site-to-site WireGuard + `nftables` debugging marathon, the theme was crystal clear: **distinguish intentional safety invariants from accidental deadlocks, and peel every packet drop one firewall hook at a time.**

![24-Hour Systems Engineering Dispatch for Dec 18 to Dec 19, 2026 covering Axonwall PR 334 slow-drip TLS reassembly and fleet sync retries, v0.23.7 fail-closed CI, Eluvix Personas PR 67, LiteRT-LM and Antigravity SDK PR 68, open Harness2 PR 69, and four-layer WireGuard debugging](/img/2026-12-19-systems-engineering-pulse.svg)

---

## 1. Slow-Drip TLS `ClientHello` vs. Retransmit Deduplication (`411bf9d1`)

When a stream inspector reassembles a fragmented TLS `ClientHello` (capped at `maxTlsHelloBufferBytes = 8192` so post-quantum key shares fit without unbounded per-flow memory) without TCP sequence numbers in the ring-event ABI, TCP retransmits become an immediate hazard: append the same segment twice and your SNI parser walks straight off the rails.

Earlier hardening added content-only retransmit deduplication—skip any incoming chunk matching `tlsHelloLastChunk` or the buffer prefix. Then **slow-drip TLS segmentation** broke it: dribble a `ClientHello` a few bytes at a time and zero-byte runs inside the TLS random or padding *legitimately repeat*, causing the deduper to silently drop real bytes and truncate the handshake before SNI ever parsed!

Commit **`411bf9d1`** inside [PR #334](https://github.com/axonwall/axonwall/pull/334) solved the tension cleanly with an explicit floor constant (`minTlsRetransmitChunkBytes = 16`):

```go
// Below 16 bytes, a repeated chunk is indistinguishable from legitimate
// slow-drip segmentation (e.g. zero runs inside TLS random / padding).
const (
    maxTlsHelloBufferBytes     = 8192
    minTlsRetransmitChunkBytes = 16
)
```

Tiny slow-drip chunks (`< 16` bytes) are appended cleanly so SNI parses end to end, while realistic segment-sized retransmits (`>= 16` bytes) matching the previous chunk or buffer prefix are still dropped. Both halves are pinned in `TestObserveTlsPayloadSlowDripReassembly` and `TestObserveTlsPayloadRetransmittedSegmentDeduped` (`threat_harvester_features_test.go`), documenting the exact trade-off honestly until the ring-event ABI carries TCP sequence numbers.

![Macro hardware photograph of braided copper coils wrapping glowing sapphire and emerald crystal droplets representing TLS stream reassembly and fleet revision latches](/img/2026-12-19-tls-stream-and-fleet-revision-latch.jpg)

---

## 2. Retryable Fleet Sync Revisions, MCP Key Ownership, and Fail-Closed `v0.23.7`

Merging **[PR #334](https://github.com/axonwall/axonwall/pull/334)** (`+575 / -123` across `30` files) and cutting **`v0.23.7`** (`f5700510`) cleared out an entire wave of subtle interactions between hardening rules and operational retries—while deliberately closing unverified **[PR #335](https://github.com/axonwall/axonwall/pull/335)** unmerged (`+8 / -2114`) after a time-boxed simplification run that removed the Eluvix console/module ran out of verification budget:

- **Retryable Failed Fleet Sync Revision Latch (`a9fdee55`):**
  Tracking `highestSentSyncRevision` per satellite at dispatch prevents duplicate or out-of-order rule pushes—*unless* the satellite `COMMAND_ACK`s `SYNC_NFTABLES` with `success: false`, which previously wedged that exact revision permanently in-process! Adding a companion **`retryableFailedSyncRevision`** map unlocks retry for that exact failed revision `N` only, clears the retryable mark immediately on re-dispatch, and keeps older revisions `< N` and duplicate pending sends rejected.
- **MCP Key Ownership (`createdByKeyId`):**
  Follow-up hardening enforces that only the MCP key that proposed a firewall commit job or created a blackhole lease may confirm or revert it—meaning fabricated `jobId`s are rejected before touching the daemon.
- **28 Hardened Test Fixtures Without Weakening a Single Validator (`540fabb6`, `c365a475`, `b46a53c8`):**
  Updated stale fixtures to match fail-closed hardening (dummy certs/keys for OpenVPN/WireGuard tests, explicit `opt-in` assertions for `containerBridgeTrust` and `includeServiceSections`, dropping banned `LD_LIBRARY_PATH` from the `cli-emacs` manifest), stopped pre-parsing masked `'********'` webhook URLs before `applyDesiredState` restores real secrets on disk ahead of Zod's `isSafeFetchUrl`, kept default `${SCRIPT_DIR}/build` allowed even when CI runners check out under a user home directory, restored executable bits on packaging/UKI scripts (`d86f3406`, `9488e570`, `97fc1b5e`). Alongside it, fourteen Dependabot PRs (**#320–#333**) merged the same day — majors included (`librenms 26.11.0`, `mariadb 13.1.2`, `node-25-bookworm-slim`, `alpine-3.24`) next to routine patch bumps (`supabase/postgres 17.12.0.008`, `golang.org/x/crypto 0.61.0`, `action-gh-release 3.0.6`, `@types/react 19.3.4`).

---

## 3. Eluvix Grows Personas, On-Device `LiteRT-LM`, and `antigravity-sdk` Harnesses

Over on [`Eluvixrouter/eluvix`](https://github.com/Eluvixrouter/eluvix), two huge PRs merged back to back (`~11,643` insertions combined) while a third opened for review:

1. **[PR #67](https://github.com/Eluvixrouter/eluvix/pull/67) [MERGED] — Personas (Phases 1–4, `+8404 / -38`, `30` files):**
   Adds **coder**, **designer**, and voice-first **secretary** personas with scoped memory, cross-persona delegation, domain progress connectors, and proactive briefings.
2. **[PR #68](https://github.com/Eluvixrouter/eluvix/pull/68) [MERGED] — `LiteRT-LM` Upstream + `antigravity-sdk` Harness (`+3239 / -33`, `41` files):**
   Built in two clean phases (*models first*, then harness):
   - Phase (a) adds the **`litert`** upstream against `litert-lm serve` (default `http://127.0.0.1:9379`), using live `/v1/models` discovery (empty catalog when down—never inventing phantom models), chat + SSE streaming + embeddings, `$0.00` local cost classification, Gemma 3/4 vision modality detection, VRAM-arbiter tracking, and full `LitertNode` editor wiring.
   - Phase (b) introduces the distinct **`antigravity-sdk`** harness kind alongside documented `LiteRTAgentConfig` (`google-antigravity==0.1.24`) and `LocalOpenAIAgentConfig` recipes.
3. **[PR #69](https://github.com/Eluvixrouter/eluvix/pull/69) [OPEN] — `Harness²` Model-Backend Recipe + Deep/Batch Harness (`+2401 / -15`, `24` files):**
   Currently open for review—wiring solver/improver routing against a pinned upstream commit (`68688175`) with explicit substrate caveats noted honestly (function tools only on Responses API, untested judge overrides not claimed).

![Technical architecture diagram comparing Axonwall PR 334 minTlsRetransmitChunkBytes=16 slow-drip TLS reassembly vs segment retransmit dedupe on the left with retryableFailedSyncRevision latches, MCP key ownership, and Eluvix PR 67, PR 68, and open PR 69 on the right](/img/2026-12-19-tls-reassembly-and-fleet-sync.svg)

![Macro hardware photograph of an obsidian and silver silicon grid illuminated with violet and cyan highlights framing a glowing emerald central gate representing on-device inference and tunnel filtering](/img/2026-12-19-litert-ondevice-and-wireguard-tunnel.jpg)

---

## 4. Four Layers of WireGuard Silence (A Classic Site-to-Site Debugging Ladder)

Nothing humbles a network engineer faster than peering two gateways over UDP and staring at `400.79 KiB sent, 0 B received`. Connecting a downstream host on **Site A** (`198.51.100.50/24` (RFC 5737 documentation address) behind `Site A Gateway`) to **Site B Gateway** (`203.0.113.10/24` (documentation address), behind an **Edge NAT UKI** at documentation IP `192.0.2.10:51822`) peeled back **four completely independent packet drops** in a row:

1. **Gate 1 — Config Precedence (`0 B received`):**
   Adding `udp/51822` to the global `hostedEdge.portForwards` block did nothing because the edge node already carried an explicit `fleet.nodes[].portForwards` list that *overrode* the global block. Moving the forward directly onto the node list got UDP past the Edge UKI.
2. **Gate 2 — Wrong Ingress Zone (`Still 0 B received`):**
   `tcpdump` on Site B immediately caught the forwarded `udp/51822` handshake arriving on **`eth0` (`lan`)**—yet our new firewall `pass` rule only matched `wan`! Adding `pass udp/51822` on `interface: lan` completed the handshake instantaneously (`3/3` pings, `~19 ms` RTT).
3. **Gate 3 — Missing Return Route for Downstream Hosts (`Gateway OK, LAN 100% loss`):**
   Site A Gateway pinged Site B cleanly, while hosts on Site A's LAN dropped 100% of replies because Site B had no return route back to Site A's LAN subnet. One `postrouting` masquerade rule solved the return path cleanly:

   ```nft
   iifname "br-lan" oifname "wg0" masquerade
   ```

4. **Gate 4 — Ping Works, SSH Hangs (`ICMP OK, TCP/22 timeout`):**
   ICMP flowed cleanly while `ssh` timed out because Site B's `inet` `input` chain allowed `tcp dport { 22, 80, 443, ... }` only on physical NICs, silently dropping `tcp/22` arriving on `wg2`. Adding the tunnel accept rule lit up SSH immediately:

   ```nft
   iifname "wg2" accept
   ```

![Four-layer site-to-site WireGuard and nftables debugging ladder using RFC 5737 documentation CIDRs showing per-node portForwards override, LAN vs WAN ingress, br-lan to wg0 masquerade, and wg2 input chain accept](/img/2026-12-19-four-layer-wireguard-debugging.svg)

---

## 24-Hour Engineering Scorecard

| Track / Repo | Problem Exposed | Fix / State | Verification |
| :--- | :--- | :--- | :--- |
| **TLS Reassembly (`411bf9d1`)** | Content dedupe dropped repeated tiny slow-drip TLS chunks | `minTlsRetransmitChunkBytes = 16` floor inside `8192B` buffer | Slow-drip + retransmit Go tests pass |
| **Fleet Sync & MCP (`a9fdee55`)** | Failed `SYNC_NFTABLES` rev latched permanently unretryable | `retryableFailedSyncRevision` unlocks exact `rev N` + `createdByKeyId` | `PR #334` merged; `v0.23.7` released |
| **Hardened Fixtures (`#334`/`#335`)** | 28 stale tests, pre-Zod masks, unverified `#335` cut | Fixtures aligned (zero validators weakened); `#335` closed unmerged | `643/643` lib tests green, `tsc` clean |
| **Eluvix (`#67`, `#68`, `#69`)** | Local runtime & persona orchestration gaps | Personas (`#67`), `LiteRT-LM` + `antigravity-sdk` (`#68`), `Harness²` (`#69` open) | `#67`/`#68` merged; `#69` under review |
| **Site-to-Site WireGuard** | Four stacked drops across Edge NAT, LAN zone, SNAT & `wg2` | Per-node forward, `lan` UDP pass, `br-lan->wg0` SNAT, `wg2` input | `3/3` ping (~19 ms) + live SSH OK |

## Takeaways

- **Content-only dedupe needs a size floor:** Without sequence numbers, never deduplicate sub-16-byte TCP chunks—zero-filled header runs legitimately repeat.
- **Dispatch latches need explicit NACK release valves:** Record `highestSent`, and release *only* the exact failed revision on `COMMAND_ACK success:false` without opening replay gaps.
- **When `ping` works and `ssh` hangs, suspect asymmetric `input` rules:** Verify every hop with `tcpdump` on the *receiving* interface name—forwarded Edge NAT traffic frequently enters on `lan`, and WireGuard `wg*` interfaces rarely inherit physical-NIC `input` rules.
- **Respect your verification budget:** Closing an unverified refactor PR (`#335`) is always cheaper than debugging a silent regression on `main`.
