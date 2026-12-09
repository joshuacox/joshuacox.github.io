---
title: "When the Kernel Calls Your Bluff: GH200 64 KiB Pages, Invisible GUP Pins, 46 Audit Seams, BPF-LSM Container Locks, and IPv6 XDP Invariants"
published: false
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - llm-inference
  - security
  - networking
  - kubernetes
  - ipv6
photo_url: /img/2026-12-06-silicon-sockets-silent-traps-banner.jpg
description: "A 24-hour systems-engineering dispatch: auditing vLLM V1 tiered offloading on live NVIDIA Grace Hopper GH200 silicon (catching invisible pin_user_pages GUP accounting, 25% ARM64 64 KiB /dev/shm padding waste, flat overlayfs O_DIRECT writes, and 2,996 tok/s FP8 vs. 17.2 GiB NVFP4+C2C tradeoffs); merging all 46 Eluvix security audit fixes and shipping 9 silicon-driven AI router upgrades; resolving six Linux edge kernel and daemon collisions including lxcbr0 wildcard DHCP, BPF-LSM blocking runc, Debian 13 SSSD status 17, and 0-byte DNSSEC trust anchors; landing honest Kubernetes KEDA/Velero/Prometheus/Spin Wasm plumbing; and codifying RFC 4890 IPv6 and XDP extension-header invariants."
---

Abstractions sound spotless in architecture slides. **Then the Linux kernel calls your bluff.**

You read `/proc/meminfo` expecting `Unevictable` to climb as an inference engine pins gigabytes of KV cache—only to find `Unevictable` sitting near zero while `Shmem` swallows half a host via kernel `pin_user_pages_fast()` (`GUP`). You migrate from x86_64 to a `64 KiB`-page Grace Hopper ARM64 kernel and quietly burn **25% of `/dev/shm` KV capacity** on per-rank page padding. You assume container `overlayfs` fails `probe_o_direct()` if it cannot match raw NVMe—yet `probe_o_direct()` returns `True` silently while cutting `O_DIRECT` write throughput nearly in half. You inspect `/proc/net/udp` for `00000000:0043`, spot a socket bound by an uninvited `dnsmasq` daemon, and trick your own DHCP watcher into thinking Kea is healthy while clients time out. And you turn on `net.ipv6.conf.<wan>.forwarding = 1`, wondering why your upstream SLAAC default route vanished overnight.

Over the past 24 hours across five parallel systems-engineering tracks, the common thread was **putting every comfortable assumption on the witness stand**—against live Hopper silicon, kernel LSM hooks, `/proc` tables, Kubernetes Helm renders, and verifier-checked XDP bytecode.

![24-Hour Systems Engineering Pulse for Dec 5 to Dec 6, 2026 covering Grace Hopper GH200 64 KiB pages and FP8 audits, Eluvix 46 audit seams plus 9 router upgrades, six Linux kernel and daemon collisions, honest Kubernetes operator plumbing, and RFC 4890 IPv6 XDP invariants](/img/2026-12-06-systems-pulse-radar.svg)

---

## 1. Grace Hopper `GH200` Empirical Audit: `64 KiB` Pages, Invisible `GUP` Pins & `FP8` vs. `NVFP4`

Yesterday's tiered vLLM offloading model needed more than roofline arithmetic—it needed an empirical reality check against live **NVIDIA Grace Hopper `GH200 480GB`** silicon running **`Linux 6.8` (`aarch64` `64K` pages)** and **`vLLM V1`**. Captured in a **636-line empirical audit draft** in **`Tekromancy/blog`**, testing every flag, Pydantic validator, `/proc/meminfo` counter, and `.safetensors` header live exposed **five concrete errata and hardware discoveries**.

![Isometric cutaway illustration of a unified GPU and CPU memory engine showing glowing cyan HBM3 stacks linked across a violet-and-gold coherent NVLink-C2C optical bridge to terraced emerald 64K-aligned LPDDR5X crystal slabs, with an amber direct NVMe optical tunnel streaking past a cracked frosted-glass overlayfs bottleneck](/img/2026-12-06-gh200-64k-gup-silicon-cutaway.jpg)

### Five Spec & Kernel Traps Caught Live

| Claim / Mental Model Audited | Measured Reality on Live `GH200 480GB` (`64K` Kernel) & `vLLM V1` |
| :--- | :--- |
| **`"secondary_tiers": ["STORAGE"]`** | **Instant `AssertionError`:** `TieringOffloadingSpec._get_secondary_tiers()` requires `dict` items dispatched via `SecondaryTierFactory`; built-in types are `['example', 'fs', 'p2p', 'obj', 'kvcr']` (with `{"type": "fs", "root_dir": "..."}` for NVMe). |
| **`offload_prefetch_step = 0` is Valid** | **Two-stage Pydantic trap:** `PrefetchOffloadConfig` declares `Field(default=1, ge=0)`, yet `OffloadConfig.validate_offload_config` (`@model_validator(mode="after")`) raises `ValueError` unless `offload_prefetch_step >= 1` whenever prefetching is active. |
| **Native vLLM Lacks `O_DIRECT` & GDS** | **Outdated assumption:** `FileSystemTierManager` auto-probes `O_DIRECT` via C++ `vllm.fs_io_C`, and `OffloadingSpecFactory` ships **`FSOffloadingSpec`** (`GDSOffloadingWorker`) driving **`cuFile`** directly (`CUFILE_PARAM_PROPERTIES_ALLOW_COMPAT_MODE = False`, `cuFileDriverOpen: SUCCESS`) with zero extra `gds_buffer_size` HBM carveout. |
| **Pinned KV Tracks Under `Unevictable`** | **Kernel `GUP` blind spot:** `SharedOffloadRegion` allocates `/dev/shm/vllm_offload_<engine_id>.mmap`, pre-faults with `MADV_POPULATE_WRITE`, and pins via **`cudaHostRegister`** (`nvidia.ko` **`pin_user_pages_fast()`**). Pinning `512 MiB` inside a container with `ulimit -l 8192` succeeded (`119.5 ms`) with **`ΔUnevictable = 0 kB`, `ΔMlocked = 0 kB`, `ΔShmem = +580,608 kB`**—and `host_register()` silently degrades to pageable DMA on failure with only a log warning! |
| **ARM64 `64 KiB` Page Alignment & `overlayfs`** | **`25%` `/dev/shm` waste + `1.90×` write tax:** `SharedOffloadRegion.BLOCK_SIZE_ALIGNMENT = mmap.PAGESIZE` (`65,536 B` on `64K` ARM64 vs. `4,096 B` on x86_64). At `block_size = 16`, a `TP=4` `NVFP4` KV chunk (`49,152 B`) wastes **25.0% of `/dev/shm`**; setting `block_size: 64` restores **`100.0%`**. Meanwhile, container `overlayfs` passes `probe_o_direct() == True` silently while capping `vllm.fs_io_C` stores at **`1,421.9 MiB/s`** (flat `1→16` threads) vs. **`2,707.2 MiB/s` write / `6,099.2 MiB/s` read** on bind-mounted host **XFS**. |

```python
# Why a 64 KiB Grace Hopper kernel eats 25% of /dev/shm at TP=4 unless block_size = 64:
BLOCK_SIZE_ALIGNMENT = mmap.PAGESIZE  # 4,096 B (x86_64) vs. 65,536 B (ARM64 64K)
raw_chunk = worker_kv_bytes_per_token * block_size  # 3,072 B * 16 = 49,152 B
aligned_chunk = ((raw_chunk + BLOCK_SIZE_ALIGNMENT - 1) // BLOCK_SIZE_ALIGNMENT) * BLOCK_SIZE_ALIGNMENT
# At block_size=16 -> aligned_chunk=65,536 B (75.0% efficiency, 25.0% dead padding!)
# At block_size=64 -> raw_chunk=196,608 B     (100.0% efficiency, 0% padding waste)
```

### Safetensors Dissection, `1,144×` Activation Spikes & `FP8` vs. `NVFP4`

Inspecting raw `.safetensors` binary headers across cached frontier checkpoints also dismantled the `"35B FP8 ≈ 33 GiB"` rule of thumb:
- A `35B` `"FP8"` MoE checkpoint actually spans **`56.03 GiB`** on disk (`59.56 GiB` HBM3 resident): **`30.00 GiB`** of `128×128` `F8_E4M3` routed experts, **`19.07 GiB`** of `FP8` Per-Layer Embedding n-gram lookup tables (`ple_ngram`), and **`6.19 GiB` across `809` modules kept in full `BF16`** (`self_attn`, `linear_attn`, router gates, vision, and embeddings). Larger hybrid MoEs scale up to **`305.79 GiB`** (`290.25 GiB` `FP8` experts + `12.90 GiB` `BF16`) and **`475.25 GiB`** (mixing `32×32` `UE8M0` `MXFP8` attention with `253.13 GiB` `FP4` routed experts and `21.95 GiB` of `F8_E8M0` scale overhead).
- Quantizing real `BF16` attention and shared-expert matrices directly on Grace cores confirmed **`128×128` `FP8` holds a `+11.0 dB` SQNR lead (`12.5×` lower MSE)** over `NVFP4` (`31.57–31.61 dB` vs. `20.54–20.62 dB`). Even more telling, injecting a real **`1,144×` Token-0 BOS `SiLU_and_Mul` activation sink** into a `64 × 4096` batch caused per-tensor dynamic `FP8` to drop `5.49 dB` and **flush `6.6%` of non-zero activations to `0.0`**, whereas **`1×128` token-group dynamic `FP8`** quarantined the outlier to one tile and preserved **`31.80 dB` (`0.0%` zeroed)** across tokens `1..63`.

![Dual-panel empirical chart contrasting measured GH200 benchmarks on the left (64K padding efficiency, XFS vs overlayfs O_DIRECT scaling, 17.1x 88K prefix TTFT speedup, and 2,996 tok/s FP8 vs NVFP4+C2C crossover) against 56.03 GiB safetensors anatomy and 9 silicon-driven router upgrades on the right](/img/2026-12-06-gh200-benchmarks-and-alignment.svg)

End-to-end through **Eluvix** across four co-resident engines occupying **`96.68 / 97.87 GiB` (`98.8%`)** of HBM3, two complementary sweet spots emerged:
1. **Native Hopper `SM90` `128×128` `FP8` (`W8A8` + `NVFP4` KV, `MTP=3`):** Delivers **`45.5–47.5K` prefill tok/s**, slashes an **`88,380`-token** prompt TTFT from **`1,941.4 ms` cold to `113.5 ms` warm (`17.1×` faster)**, scales to **`2,996.3 tok/s` aggregate (`7.22 tok/J` at `415.3 W`)** at `C = 16`, and sweeps a 5-task deterministic engineering suite (`5/5`) in **`6.98 s`** total.
2. **`NVFP4` (`W4A16`) + `900 GB/s` NVLink-C2C MoE Expert Spill (`17.22 GiB` HBM):** Cuts HBM3 footprint **`3.46×`** and streams **`58.0–71.9 tok/s`** (`40–78×` faster than `0.74–1.47 tok/s` dense PCIe Gen5 UVA!). Yet because lower precision lengthens `<think>` verification chains while `W4A16` + C2C runs slower per token, the 5-task reasoning suite slowed **`15.3×` (`107.08 s`)**—proving why L7 complexity routing belongs in front of heterogeneous GPUs.

---

## 2. Merging All 46 Audit Fixes & Nine Silicon-Driven Upgrades in `Eluvixrouter/eluvix`

Yesterday we highlighted the Paperclip adapter fixes (`fac5a4c`); over the past 24 hours, **`Eluvixrouter/eluvix`** merged the full **`fix/all-46-audit-findings` PR #59 (`+2,057 / -373` across 86 files, 4 commits)**—covering Deployment/Helm/Sandbox (`f3364b9`), Web Apps (`b23a9ae`), and Router-Core (`2256327`):

- **Deployment & Sandbox Hardening (`H1`, `M12–M16`, `L20–L25`):** Fail-closed sandbox boundary, non-root `USER node` across simulation containers, fail-closed production ingress, chart-managed Secrets, pinned Ollama `0.40.16`, Compose resource limits, `runAsNonRoot` + `NetworkPolicy` Helm defaults, tightened `k3d` NodePorts (`30000–32767`), `.env*` `.dockerignore` hygiene, and `timingSafeEqual` checks in simulation servers.
- **Web Apps & Router-Core (`H2`, `M1–M3`, `M7–M11`, `L1–L6`, `L11–L19`):** In-handler tool auth, strict readonly blocks, `requiredScope` enforcement on chat/memory/export/eval routes, DNS-aware chat SSRF validation, `10 MB` upstream body caps, resolved `SecretRef`s across all harness forwarders, `CLAUDE_MEM_LOCAL_API_TOKEN` added to the child-env denylist, and strict `identity.ok` checks.

Even better: PR #59 explicitly documented its remaining **`H2`/`M7` connect-time DNS pinning caveat**—and an immediate **9-enhancement architectural sprint** (verified across **688 passing `@eluvix/router-core` tests** across 63 active files + **272/272 `nextjs` tests** + clean `nextjs` and `githubio` production builds with **zero Turbopack warnings**) closed that caveat while turning every GH200 empirical finding into first-class router infrastructure:

1. **Socket-Pinned DNS Fetch (`pinned-fetch.ts`):** Resolves `dns.lookup(hostname, { all: true })` once per hop, rejects any blocked/IMDS/link-local IP, and connects TCP/TLS sockets directly to the validated IP via `createConnection` (preserving TLS `servername` SNI) with same-origin-only redirect traversal—eliminating DNS-rebinding TOCTOU completely.
2. **ETTC Latency Prediction & `<think>` Normalization (`ettc.ts`):** Tracks per-upstream EWMA TTFT, decode `tok/s`, and reasoning-token amplification, emits `x-eluvix-ettc-ms`, and normalizes `reasoning_effort: 'none'` to `chat_template_kwargs.enable_thinking = false` on vLLM/SGLang (so reasoning tokens don't stall simple turns).
3. **Block-Boundary Prefix-Cache Radix Router (`prefix-radix.ts`):** Replaces whole-prompt string matching with a `256`-character (~64-token) chunk radix tree under `switchyard.kvPrefixAffinity`, promoting warm upstreams (`hitRatio >= 0.25`) and emitting `x-eluvix-kv-radix-hit-ratio`.
4. **First-Class `llama.cpp` Engine & Node (`llamacpp.ts` + `LlamaCppNode.tsx`):** Adds `/slots` KV/queue telemetry polling, `/props` model fallback discovery, launch-script compilation, and `LLAMACPP_CONTEXT_SQUEEZE` diagnostics across Next.js, Desktop, and static docs.
5. **Zero-VRAM `.safetensors` Header Inspector (`safetensors-inspector.ts`):** Exposes admin-gated `POST /api/v1/vllm/inspect-checkpoint` so operators see exact `FP8`, `BF16`, `PLE`, and scale footprints before allocating HBM.
6. **ARM64 `64K` `block_size: 64`, `FSOffloadingSpec` & Host `Shmem`/Power Gauges:** Wires `blockSize: 64`, native `FSOffloadingSpec` (`gds` vs. `posix`), `overlayfs` mount warnings, and Prometheus gauges (`eluvix_host_shmem_mib`, `eluvix_host_mem_available_mib`, `eluvix_gpu_power_watts`) straight into `/api/v1/metrics`.
7. **Neural Classifier Sidecar (`guard.ts`):** Supports external `Qwen3Guard` / `Llama-Guard` input + output checks with `failClosed` semantics and hop-loop protection (`x-eluvix-hops`).
8. **Zero Turbopack File-Tracing Warnings & CI Doc Guard:** Annotates dynamic runtime paths with `/*turbopackIgnore: true*/` and enforces `node scripts/doc-claims-check.mjs` in CI (**`55` routes, `55` `X-Eluvix-*` headers verified**).
9. **Bidirectional MCP `2025-06-18` Extensions (`mcp-server.ts`):** Adds `resources/templates/list` (`eluvix://route-explain/{prompt}`), live telemetry/spend/redacted-topology resources, and `sampling/createMessage`.

---

## 3. Six Linux Edge & Kernel Collisions (`v0.17.0`–`v0.17.2` + `58/66` Audit Close-Out)

While Eluvix hardened the AI routing layer, **`axonwall/axonwall`** cut **`v0.17.0` (`cba8d0df`), `v0.17.1` (`00b4607a`), and `v0.17.2` (`41d7e10c`)**, closed the final 8 verified issues from its November security audit in **PR #258 (`58/66` closed, `docs/audit-closeout.md`)**, and cleared a deep-dive multi-subsystem bug hunt (**386 `@axonwall/lib` tests, 140 controller tests, 173 UI tests, and full Go `axonwalld` / `ebpf` / `engine` suites green**).

![Isometric cutaway illustration of a hardened Linux kernel network and storage citadel showing a neon-cyan circular BPF-LSM security ring inspecting emerald container runtime capsules, a brass-and-turquoise switchboard deflecting an amber wildcard wave away from braided cyan DHCP lanes, and a sapphire Btrfs storage vault shielding a golden cryptographic key away from churning purple container gears](/img/2026-12-06-kernel-sockets-lsm-citadel.jpg)

Six kernel, socket, and daemon collisions from the past 24 hours illustrate how tightly Linux subsystems interact when pushed to production:

1. **The `lxcbr0` `0.0.0.0:67` Hijack & `/proc/net/udp` Socket-Watcher Illusion (`16b0e574`):**
   Enabling stock `lxc-net.service` launches `dnsmasq` listening on wildcard `0.0.0.0:67`, stealing UDP `:67` before `kea-dhcp4-server` can bind physical LAN/OPT interfaces. Worse, the daemon's socket healer (`keaMissingRunningInterfaceSockets`) parsed `/proc/net/udp` for `:0043` (`67`), saw `00000000:0043`, and assumed *Kea* was listening on `*`! Fix: move LXC behind an optional `lxc` plugin (`lxc.service` without `lxc-net.service`) with Kea natively serving `10.0.3.0/24` on `lxcbr0`, and gate the wildcard check strictly on `slices.Contains(ifaces, "*")`.
2. **BPF-LSM `restrict_bpf_load` Blocking K3s `runc` (`lsm_guard.go`, `k3s.go`):**
   On hardened nodes enforcing `lsm/bpf (BPF_PROG_LOAD)`, K3s extracts its embedded `runc` binary dynamically under `/var/lib/rancher/k3s/data/<hash>/bin/runc`. Because the inode wasn't in the static allowlist—and `k3s.service` / `k3s-agent.service` lacked `LimitMEMLOCK=infinity`—every pod stalled in `CreatePodSandbox`. Dynamic `k3s/data/*/bin/runc` + runtime path discovery (`runc`, `crun`, `lxc-start`, `tc`) paired with live `RefreshAllowlist()` around `k3s` restarts and `LimitMEMLOCK=infinity` unblocked pod sandboxes cleanly while keeping BPF enforcement active (`attached: true, degraded: false`).
3. **Debian 13 SSSD Exit Status `17` (`sssd.go`):**
   When `sssd.conf` declares explicit `services = nss, pam, ssh`, leaving Debian 13's systemd socket-activated units (`sssd-nss.socket`, `sssd-pam.socket`, `sssd-ssh.socket`, `sssd-sudo.socket`, `sssd-autofs.socket`, `sssd-pac.socket`) enabled triggers `sssd_check_socket_activated_responders` to abort with **status `17`**. Disabling and resetting those socket units inside `disableConflictingSSSDSockets()` before restarting `sssd` eliminates the boot-time collision.
4. **0-Byte Unbound `root.key` Recovery & Btrfs `@var_lib_rancher` Isolation (`service_ctl.go`, installers):**
   If a node hits 100% disk exhaustion during DNSSEC anchor updates, `/var/lib/unbound/root.key` can truncate to **0 bytes**—preventing `unbound` from starting even after space is reclaimed. Meanwhile, keeping `/var/lib/rancher` inside the root Btrfs `@` subvolume meant Snapper snapshots pinned stale container layers across upgrades. The daemon now runs `ensureUnboundRootKeyAt("/var/lib/unbound/root.key", "/usr/share/dns/root.key")` before `unbound` starts, while Debian/Alpine installers isolate `@var_lib_rancher` onto its own subvolume and tighten Snapper retention limits.
5. **`UpdateUser` Pre-Existing System Group Trap (`users.go` + Users UI):**
   Editing an existing user's secondary groups failed with `cannot assign privileged or system group` whenever the account *already* belonged to a system group—and the edit UI rendered system groups as selectable options. Passing an `allowedExisting` map into `validateRequestedUserGroups` preserves legitimate pre-existing memberships while still blocking new privilege escalation, and hides system groups from the UI picker:

```go
// 1) Refuse to assume wildcard UDP :67 belongs to Kea unless Kea actually configured "*":
if boundUDP67["00000000:0043"] && slices.Contains(ifaces, "*") {
    return nil
}

// 2) Block assigning new privileged/system groups while preserving existing memberships on edit:
if (privilegedSystemGroups[g] || sysGroups[g]) && !allowedExisting[g] {
    return nil, fmt.Errorf("cannot assign privileged or system group %q", g)
}
```

6. **Security Audit Close-Out (`axonwall/axonwall` PR #258):**
   Closed the remaining 8 verified findings (`58/66` closed): mutating MCP tools fail closed if the audit trail isn't writable (`#211`), K3s BPF `profileId` validates against a strict allowlist before YAML rendering (`#227`), `/metrics` demands both fleet mTLS and admin token (`#228`), daemon tools cap concurrency at `2` (`#230`), dev-mode and system-socket fallback require explicit env opt-in (`#233`), telemetry DNS guards pin the validated IP without TOCTOU (`#234`), and firewall ruleset/audit trails require operator scopes rather than `mcp:telemetry:read` (`#235`) with redacted `auditMetadata` (`#236`).

![Dual-panel engineering diagram comparing six Linux kernel and daemon collisions fixed in v0.17.0 to v0.17.2 on the left with honest Kubernetes operator plumbing (PR #163) and RFC 4890 IPv6 XDP invariants on the right](/img/2026-12-06-linux-edge-k8s-ipv6-matrix.svg)

---

## 4. Honest Kubernetes Plumbing (`DeployCoop/vigilant-octo-waffle` PR #163) & MDX Docs

Fresh off wiring all 14 Kubernetes operator studios to real cluster state, **`DeployCoop/vigilant-octo-waffle` PR #163 (`+3,611 / -38` across 24 files)** landed four disciplined operational follow-ups—verified across **`780` orchestrator tests + `390` web tests + `90` shell harness tests** and **6 live `helm template` renders** (`KEDA`, `Velero`, `MinIO Tenant`, `kube-prometheus-stack`, `Spin Operator`, `runtime-class-manager`), while explicitly refusing to fake live-cluster sync claims where no `kubectl` context was present:

| Component | Real Plumbing Shipped in PR #163 | What Stayed Honestly Off / Unclaimed |
| :--- | :--- | :--- |
| **`KEDA 2.21.1`** | Catalog app (`argo/keda/argocd.yaml`) rendering `31` objects including all `6` CRDs (`scaledobjects.keda.sh`) under `templates/crds/` so ArgoCD syncs natively without `skipCrds`, with ServiceMonitors wired. | Studio keeps its `503`-until-installed CRD gate untouched until cluster sync creates the CRDs. |
| **`Velero` Real BSL** | Switches from placeholder to in-cluster MinIO (`velero-plugin-for-aws:v1.13.1`, path-style S3), pre-creating the `velero-backups` bucket on `minio-tenant` so BSL validation succeeds (`14` rendered objects, zero `"example"` strings). | **`EnableCSI` kept `false`**: hostpath is default and OpenEBS CSI snapshots are disabled—refusing to advertise fake CSI snapshots. |
| **`Prometheus 10d → 30d`** | Extends `kube-prometheus-stack` `prometheusSpec.retention` from `10d` to **`30d`** so Sloth `ratio_rate30d` burn windows see a full month of history (`130` objects). | Plainly states cost: TSDB usage grows **`~3×`** against an unchanged **`50Gi` PVC** (`retentionSize` unset). |
| **`Spin 0.6.1` + Wasm** | Adds `spin-operator` (`17` objects) + `runtime-class-manager` (`wasmtime-spin-v2` via Shim `0.28.0`) and fixes dead `localhost:5000` registry refs to **`localhost:5001`**. | Skips the conflicting upstream `spin` RuntimeClass file and **refuses to invent a fake `.wasm` image** until Spin CLI pushes a real artifact. |

On the documentation front, **`axonwall/docs` PR #1 (`+2,690 / -2` across 19 files)** stood up the standalone `@next/mdx` static-export docs repository (`Next.js 15` / `React 19` / `Tailwind 4`) wired via `<link rel="canonical">` hygiene back to the primary site so multi-guide migrations can roll in cleanly.

---

## 5. IPv6 Edge Defense Deep Dive (`Tekromancy/blog`, `1,169` Lines): Where IPv4 Muscle Memory Fails

Rounding out the 24-hour output, a **1,169-line systems-engineering draft** in **`Tekromancy/blog`** (`ab2d621`) codified why importing IPv4 firewall habits breaks dual-stack perimeters on day one—and backed it up with an unrolled, verifier-clean **XDP bounded extension-header guard**:

- **Split `hoplimit 255` (NDP) from `hoplimit 1` (MLD):** Grouping ICMPv6 types under one generic `accept` rule either breaks Multicast Listener Discovery (`130–132, 143`, mandatory `hoplimit 1`) or opens Neighbor Discovery (`133–136`, mandatory `ip6 hoplimit 255` per RFC 4861) to off-link spoofing across the internet.
- **Allow PMTUD Errors (`1, 2, 3, 4`) *Before* `ct state invalid drop`:** Because IPv6 routers never fragment in flight, `Packet Too Big (Type 2)` errors tied to WireGuard, stateless NPTv6, or aged UDP flows often look `INVALID` to `nf_conntrack`. Rate-limiting ICMPv6 errors *above* the `invalid` drop saves tunnels from silent MTU blackholes.
- **Drop `fe80::/10` in `forward`, Never `prerouting raw`:** Putting `fe80::/10` in a global `prerouting` bogon drop kills upstream Router Advertisements and `DHCPv6-PD` (`UDP 547 → 546`) the moment neighbor entries expire.
- **Remember the `accept_ra = 2` & `IPPROTO_AH` Stride Traps:** Setting `net.ipv6.conf.<wan>.forwarding = 1` silently disables SLAAC RA processing unless `accept_ra = 2` is explicit. Meanwhile, inside XDP extension-header walkers (`#pragma unroll`), **`IPPROTO_AH` (`51`)** breaks the `(hdrlen + 1) * 8` rule shared by Hop-by-Hop (`0`), Routing (`43`), and Destination Options (`60`):

```c
/* XDP IPv6 Extension-Header Stride (RFC 8200 vs. RFC 4302 AH):
 * - IPPROTO_AH (51) encodes length in 32-bit words minus 2: (hdrlen + 2) * 4
 * - Standard exthdrs (0, 43, 60, 135) encode 8-octet units minus 1: (hdrlen + 1) * 8
 * Applying the wrong formula jumps straight past TCP/UDP headers—or stalls verification! */
__u32 hdr_bytes = (nexthdr == IPPROTO_AH)
    ? ((__u32)opt->hdrlen + 2U) * 4U
    : ((__u32)opt->hdrlen + 1U) * 8U;
```

---

## The Takeaway: Five Rules for When the Kernel Calls Your Bluff

1. **Audit `/proc/meminfo` and OS page sizes on actual silicon:** `cudaHostRegister` hides GUP-pinned `/dev/shm` pages under `Shmem` rather than `Unevictable`, `64 KiB` ARM64 pages turn `block_size=16` into `25%` memory waste, and `overlayfs` passes `probe_o_direct()` silently while cutting store speed nearly in half.
2. **Pin DNS to the socket, not just the validator:** Validate once, open the TCP/TLS socket straight to the resolved IP, and normalize `<think>` controls alongside ETTC latency so reasoning models don't bottleneck lightweight turns.
3. **Never infer daemon health from a wildcard port alone:** Check `/proc/net/udp` `00000000:0043` against the daemon's *actual* configured interfaces, keep dynamic container runtimes (`k3s/data/*/bin/runc`) refreshed in BPF-LSM allowlists, disable conflicting socket units (`sssd-*.socket`), and separate container subvolumes from root snapshots.
4. **Refuse synthetic green lights in cluster ops:** Leave `EnableCSI: false` when snapshots aren't backed by a real CSI `VolumeSnapshotClass`, state `3×` TSDB growth plainly when tripling Prometheus retention, and never fake `.wasm` demo images.
5. **Respect IPv6 link-local and header-chain physics:** Separate `hoplimit 255` NDP from `hoplimit 1` MLD, guard `PMTUD` above `invalid` drops, isolate `fe80::/10` drops to `forward`, and double-check `IPPROTO_AH` stride math at XDP.
