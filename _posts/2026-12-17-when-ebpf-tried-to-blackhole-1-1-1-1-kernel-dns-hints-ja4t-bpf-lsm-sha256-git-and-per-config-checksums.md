---
title: "When eBPF Tried to Blackhole 1.1.1.1: Splitting Kernel DNS Hints, Spec JA4T, Live BPF-LSM Inode Refresh, SHA-256 Git CI, and Per-Config Checksums"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - ebpf
  - linux
  - security
  - networking
  - git
  - dns
photo_url: /img/2026-12-17-ebpf-entropy-ja4t-sha256-banner.jpg
description: "A 24-hour systems-engineering dispatch: fixing an eBPF DNS tunneling heuristic that flagged 93% of episodes and recommended blackholing 1.1.1.1 by splitting query-only kernel hints from userspace Shannon entropy and unsafe-target guards (Axonwall PR #308); populating client-SYN JA4T and multi-record TLS SNI (PR #313); adding 15-second BPF-LSM inode refresh and Docker bridge nftables rules (PR #314); fixing phantom WAN route suppression, raw GPT ESP discovery, and a Next.js node:net client-bundle regression (PR #306-#312); launching axonwall/repospec with GIT_DEFAULT_HASH=sha256 CI; and replacing placebo DNS checksums with atomic per-config validation in SyncLift/netosync PR #7."
---

An in-kernel `eBPF` classifier that can recommend firewall actions is only one naive loop away from blackholing `1.1.1.1`.

Over the past 24 hours across nine merged pull requests in [`axonwall/axonwall`](https://github.com/axonwall/axonwall) (**#306–#314**), a fresh monorepo launch in [`axonwall/repospec`](https://github.com/axonwall/repospec), atomic DNS verification fixes in [`SyncLift/netosync`](https://github.com/SyncLift/netosync/pull/7), and multi-repo releases across [`DeckNexus/decknexus`](https://github.com/DeckNexus/decknexus), [`WatchTalk/watchtalk-wearos`](https://github.com/WatchTalk/watchtalk-wearos), [`DeployCoop/vigilant-octo-waffle`](https://github.com/DeployCoop/vigilant-octo-waffle/pull/183), and [`Tekromancy/blog`](https://github.com/Tekromancy/blog/pull/1), one architectural rule kept repeating: **keep kernel and fast-path heuristics strictly advisory, validate every assumption against real hardware and client bundlers, and never ship a safety check that can silently act as a placebo.**

![24-Hour Systems Engineering Dispatch for Dec 16 to Dec 17, 2026 covering Axonwall eBPF DNS entropy and spec JA4T fixes, 15s BPF-LSM inode refresh, pure-JS IP validation, axonwall/repospec SHA-256 CI, and netosync per-config checksums](/img/2026-12-17-systems-engineering-pulse.svg)

---

## 1. When eBPF Tried to Blackhole `1.1.1.1` (`axonwall/axonwall#308`)

In `threat_harvester.c`, the early DNS tunneling heuristic checked UDP packets on **either** `dst_port == 53 || src_port == 53`, counted digits, hyphens, and underscores across bytes `12..31`, and set `HARVESTER_ANOM_DNS_ENTROPY` whenever `high_ent >= 12`.

On live traffic, two bugs stacked immediately:
1. Checking `src_port == 53` flagged **DNS response flows**, meaning the source IP of the flagged flow was the upstream resolver (`1.1.1.1`, `8.8.8.8`, or local DNS).
2. Userspace treated the raw eBPF flag alone as `silver_malicious` (`T1071.004`) with `dnsEntropy=0`—labelling roughly **93% of observed episodes** malicious and recommending a blackhole rule against upstream resolvers!

[PR #308](https://github.com/axonwall/axonwall/pull/308) cleanly split detection between fast-path hint and userspace math:

- **Kernel TC eBPF becomes a query-only hint (`805720bf`):** Only inspect query direction (`dst_port == 53`) with the DNS header response bit clear (`(probe[2] & 0x80) == 0`) and a long first label (`probe[12]` between `32` and `63`). Regenerated both `amd64` and `arm64` bytecode objects with `bpf2go`.

```c
/* DNS tunneling hint only: query direction (dst port 53, QR=0) with a
 * long first label. Escalates payload to userspace for real Shannon
 * entropy; the hint alone never labels a flow malicious. */
if (iph.protocol == IPPROTO_UDP && dst_port == 53 && l7_avail >= 32) {
    if (bpf_skb_load_bytes(skb, l7_off, probe, 32) == 0 &&
        (probe[2] & 0x80) == 0 && probe[12] >= 32 && probe[12] <= 63) {
        fval->dns_qlen = probe[12];
        anom |= HARVESTER_ANOM_DNS_ENTROPY;
        fval->tier1_escalated = 1;
    }
}
```

- **Userspace parses `qname`, computes real Shannon entropy, and enforces safe targets (`771b8791`):** `threat_harvester_dns.go` requires a `>= 32`-byte label with `>= 3.8` bits/char entropy *and* batch volume `>= 3` (`>= 8` queries with `TXT`/`NULL` or a `>= 60`-char `qname` against known resolvers). Meanwhile, `recommendedMcpTool` refuses to target protected own IPs, RFC1918, CGNAT, link-local, loopback, or public resolvers—issuing `sinkhole_dns` when the source is internal (operator review otherwise) and stripping unsafe recommendations even if a teacher LLM suggests them.

![Dual-deck brushed titanium cutaway showing raw cyan and amber packet pulses entering an emerald kernel slit while only long-wavelength pulses escalate vertically into a sapphire optical prism analyzer](/img/2026-12-17-ebpf-kernel-userspace-filter.jpg)

---

## 2. Client-SYN Spec JA4T, Multi-Record SNI, and 15-Second BPF-LSM Refresh (`#313`, `#314`)

Two more kernel/userspace upgrades completed the day's telemetry and containment work:

- **Honest Features Over Synthetic Averages (`PR #313`, `+905/-143` across `10` files):**
  Previously, JA4T TCP fingerprints were fabricated from server `SYN-ACK` packets instead of client `SYN` handshakes, and TLS `ClientHello` SNI extraction broke across split or slow-drip TLS records. PR #313 restricts spec JA4T strictly to client `SYN` packets, adds stateful multi-record/slow-drip SNI reassembly, and populates real `dns_entropy` across DNS episodes—while immediately discarding captured payloads once features are computed so raw packets are never stored.
- **Dynamic 15-Second BPF-LSM Inode Refresh + Docker Bridge Rules (`PR #314`, `+303/-24`):**
  Installing Docker or updating system binaries *after* `axonwalld` booted used to trap new container processes behind stale BPF-LSM inode maps until the daemon restarted. `lsm_guard.go` now watches all trusted paths, rescans on a **15-second cadence**, and evicts stale inodes live. On the packet filter side, the `nftables` compiler now generates `docker0` and `br-*` forward/input accepts mirroring `cni0`/`flannel` while explicitly excluding `br-lan`, `br-wan`, and managed bridges so container networking works cleanly out of the box.

![Technical architecture diagram detailing PR 308 query-only eBPF hint plus userspace Shannon entropy and unsafe-target guards on the left, alongside PR 313 client-SYN JA4T, slow-drip SNI reassembly, and PR 314 15-second BPF-LSM inode refresh on the right](/img/2026-12-17-ebpf-dns-oracle-and-ja4t.svg)

---

## 3. Bare-Metal Probes, Client Bundles, and CI Supply Chain (`#306`–`#312`)

Refactoring shared utilities without checking bundler reachability is one of the fastest ways to pass unit tests and break production builds simultaneously:

1. **The `node:net` Client-Bundle Regression (`PR #307 -> PR #309`):**
   Swapping hand-rolled IP checks in `packages/axonwall_lib/src/util/index.ts` for `import { isIPv4, isIPv6 } from 'node:net'` passed Node tests and immediately broke Next.js production builds because UI pages import Zod schemas that pull in `util`. Commit `2e48e59c` restored pure-JS `isValidIPv4` / `isValidIPv6` validation (including leading-zero rejection and `0..255` bounds) with zero `node:*` builtins:

   ```ts
   // Client-reachable (schemas -> UI pages): must stay pure JS with no node:* imports.
   export function isValidIPv4(ip: string): boolean {
     const parts = ip.split('.');
     if (parts.length !== 4) return false;
     for (const part of parts) {
       if (!/^\d+$/.test(part)) return false;
       const num = Number.parseInt(part, 10);
       if (num < 0 || num > 255) return false;
       if (part.length > 1 && part.startsWith('0')) return false;
     }
     return true;
   }
   ```

2. **Why `blkid` Alone Misses EFI Partitions + Phantom WAN Routes (`PR #306`):**
   On real hardware, `util-linux blkid` never emits `PARTTYPE`, leaving selective installers blind to unlabelled EFI System Partitions (`c12a7328-f81f-11d2-ba4b-00a0c93ec93b`). Commit `dbdeef44` parses raw GPT/MBR headers from the first `256 KiB` of the disk (`EnumerateExistingPartitions`), preferring typed ESPs while retaining a label fallback for `AXON_EFI`. Meanwhile, `ab199698` and `8dae1c46` stop phantom/non-existent WAN interfaces from suppressing the active LAN default route.
3. **CI Pins, Cosign/SBOM & Timeouts (`PR #310`–`#312`):**
   Pinned Node/Go setups across build workflows, added `cosign` + SBOM attestation and Helm lint flags to container builds, fixed YAML indentation regressions (`31764e60`), and raised the controller test-file timeout from `30s` to `120s` after a cumulative e2e file was cancelled at exactly `30,001ms` with zero failures.

![Dark studio hardware macro showing a machined titanium magnetic ring illuminating fresh emerald security pins while ejecting dimmed amber shards beside a sapphire hexagonal vault linked by twin fiber conduits](/img/2026-12-17-lsm-inode-ring-and-sha256-vault.jpg)

---

## 4. Launching `axonwall/repospec` With SHA-256 Git CI, Plus Atomic `netosync` Checksums

Outside core firewall work, three infrastructure repos tackled Git internals, DNS plan atomicity, and monorepo splits:

- **`axonwall/repospec` & `GIT_DEFAULT_HASH=sha256` (`14a3fd1`, `71bf9ab`, `ed34ff2`):**
  Shipped the `repospec` CLI and Next.js static site (`6,231` insertions in the initial CLI commit) with tamper-proof spec locking, Spec Kit integration, and OpenAI-compatible plus direct provider routing. When CI workflows tripped on a **SHA-256 object-format Git repository**, setting `GIT_DEFAULT_HASH: sha256` in the checkout step fixed `actions/checkout@v4` immediately across both CI and GitHub Pages deployments:

  ```yaml
  - name: Checkout repository
    uses: actions/checkout@v4
    env:
      GIT_DEFAULT_HASH: sha256
  ```

- **`SyncLift/netosync#7` — Killing Placebo Checksums:**
  Live DNS testing exposed two flaws in `scripts/octodns_sync.py`: when bundled configs omitted checksum enablement, passing a bogus checksum succeeded silently, and using a *single* global checksum across dual configs allowed partial commits where one config applied and the other failed. Binding per-config checksums, refusing count mismatches pre-apply, and forcing checksum computation closed both loopholes (`44/44` tests green).
- **Monorepo Splits & Release Pipelines:**
  Converted [`DeckNexus/decknexus`](https://github.com/DeckNexus/decknexus) into a `pnpm` monorepo (`apps/web`, `plugins/decknexus`) at `v0.3.0`, stood up [`WatchTalk/watchtalk-wearos`](https://github.com/WatchTalk/watchtalk-wearos) as its own repo carrying its earlier history, landed Kasm agent-config docs, Guacamole `storageClassName`, `CreateNamespace` headers, and Supabase studio liveness fixes in [`DeployCoop/vigilant-octo-waffle#183`](https://github.com/DeployCoop/vigilant-octo-waffle/pull/183), bumped `namgen` to `v2.1.0`, and merged trust/SEO remediation in [`Tekromancy/blog#1`](https://github.com/Tekromancy/blog/pull/1).

![Architecture diagram contrasting Next.js node:net client-bundle revert, raw 256 KiB GPT PARTTYPE probing, and GIT_DEFAULT_HASH=sha256 CI on top against SyncLift/netosync PR 7 atomic per-config checksum validation below](/img/2026-12-17-client-bundle-sha256-and-checksums.svg)

---

## 24-Hour Engineering Scorecard

| Component / Repo | Failure Mode Caught | Structural Fix | Verified Scope |
| :--- | :--- | :--- | :--- |
| **eBPF DNS Oracle (`#308`)** | `src_port==53` flagged resolver replies (~93% FP) | Query-only `QR=0` + `>=32B` kernel hint, Shannon `>=3.8`, resolver whitelist | `amd64`/`arm64` `.o` + Go tests |
| **Features & LSM (`#313`/`#314`)** | Server `SYN-ACK` JA4T, stale post-boot inodes, blocked `docker0` | Client-SYN JA4T, slow-drip SNI, `15s` inode evict, `br-*` nft accepts | `623/623` lib (`#314`) + `22` harvester tests (`#313`) |
| **Routes, ESP & UI (`#306`/`#309`)** | `blkid` lacks `PARTTYPE`; `node:net` broke Next UI; phantom WAN | Raw `256 KiB` GPT header probe; pure-JS IP validator; LAN route guard | `esp_discovery_test` + Next build |
| **`axonwall/repospec`** | `actions/checkout@v4` failed on SHA-256 Git repo | Added `GIT_DEFAULT_HASH: sha256` + shipped CLI & direct providers | CI + Pages workflows green |
| **`SyncLift/netosync#7`** | Placebo optional checksums & partial dual-config commits | Forced checksum compute + per-config hash vector & pre-apply count check | `44/44` pytest + `ruff` clean |

## Key Takeaways

- **Never put policy verdicts on packet-level heuristics alone:** Let eBPF flag suspicious hints (`QR=0 && qlen >= 32`) cleanly, compute entropy and resolver safety in userspace, and forbid self/RFC1918/resolver blackholes in code.
- **Audit shared TypeScript helpers like browser code:** Any utility imported by Zod schemas or validation types will eventually land inside a client bundle where `node:net` fails compilation.
- **Don't trust `blkid` alone for `PARTTYPE`, or `actions/checkout` for SHA-256 defaults:** Probe raw GPT/MBR headers for firmware GUIDs and set `GIT_DEFAULT_HASH: sha256` explicitly when automating modern Git repos.
