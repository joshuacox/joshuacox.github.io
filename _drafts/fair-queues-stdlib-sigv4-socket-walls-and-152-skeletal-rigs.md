---
title: "Fair Queues, Zero-SDK SigV4, Socket-Layer Walls, and 152 Skeletal Rigs"
published: false
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - networking
  - security
  - linux
  - ebpf
  - ai-agents
  - devops
  - gamedev
photo_url: /img/2026-11-29-fair-queues-sigv4-socket-walls-and-150-rigs-banner.jpg
description: "A 24-hour systems-engineering field dispatch: bounding UDP telemetry queues with per-exporter fairness, hand-rolling AWS SigV4 dynamic DNS with zero cloud SDK bloat, deleting simulated agent harnesses and locking down telemetry gates, surviving 1,350+ file clean-break renames and unprivileged updater CI sandboxes, pinning sockets against DNS rebinding and IPv6 smuggling, and crossing 152/152 painted 2D skeletal rigs."
---

Every once in a while, a 24-hour engineering sprint stitches together half a dozen wildly different layers of the computing stack—and somehow they all end up teaching the exact same lesson: **draw hard boundaries, refuse fake abstractions, and automate the verification loop until regressions have nowhere to hide.**

Over the past day, the workbench bounced from kernel-adjacent UDP packet queues and stdlib-only cryptographic signers, through multi-agent runtime hygiene, 1,350-file package renames, unprivileged CI sandboxes, and socket-layer SSRF walls, all the way out to finishing a **152-unit 2D procedural skeletal rigging pipeline** with headless contact-sheet regression tests.

Here is the full systems-engineering pulse before we drop into the architectural trenches:

![24-Hour Systems Engineering Pulse across UDP Fair Queuing, Zero-SDK SigV4, Agent Runtime Hygiene, Release & CI Sandboxing, Socket-Layer SSRF Defense, and 152-Unit 2D Rigging](/img/2026-11-29-systems-engineering-pulse.svg)

---

## 1. Per-Exporter Fair Queuing: Stopping One Loud Router from Starving a UDP Collector

High-throughput network telemetry collectors (NetFlow v5/v9, IPFIX, sFlow) share a classic structural trap: a single hot UDP socket drains `SO_RCVBUF` and pushes datagrams into a shared worker queue. On calm networks, that design looks clean and effortless. The moment one misconfigured edge router enters a flow-export loop—or a hostile sender blasts spoofed UDP datagrams at the listener—**a single exporter fills the entire shared queue**, causing the collector to silently drop telemetry from every healthy device on the wire.

Worse yet, if the socket reader blocks waiting for a slow downstream storage sink, the kernel socket buffer overflows indiscriminately and the collector goes blind across the entire fleet.

![Isometric cutaway of a high-speed network intake manifold throttling a noisy crimson packet flood while cyan and emerald telemetry streams flow cleanly into the core](/img/2026-11-29-udp-fair-queue-manifold.jpg)

The fix is a **two-level bounded ingest queue with per-exporter fairness** and **drop-newest backpressure**:

| Parameter | Bound | Why It Matters |
| :--- | :--- | :--- |
| **Listener Global Cap** | `1,024` datagrams / listener | Guarantees strict memory ceilings under DDoS or bursty traffic. |
| **Per-Exporter Budget** | `128` datagrams / exporter | Prevents any single noisy peer from consuming more than 12.5% of the listener queue. |
| **Exporter Cardinality Cap** | `256` tracked exporters | Stops spoofed-source IP floods from turning the tracking map into an unbounded OOM vector. |
| **Overload Policy** | **Drop-newest** + atomic shed counters | Keeps the UDP `ReadFromUDP` loop completely non-blocking while exposing exact drop telemetry. |
| **Alert Hygiene** | Rate-limited warning (`1 / min`) | Alerts operators to active shedding without letting an attacker turn a packet flood into a disk-filling log storm. |

In Go, keeping the hot path lock-light and allocation-lean looks conceptually like this:

```go
type FairIngestGate struct {
    mu              sync.Mutex
    maxGlobal       int
    maxPerExporter  int
    maxExporters    int
    globalDepth     int
    perExporter     map[netip.Addr]int
    shedCount       atomic.Uint64
    lastWarnUnixSec atomic.Int64
}

func (g *FairIngestGate) TryAdmit(src netip.Addr) bool {
    g.mu.Lock()
    defer g.mu.Unlock()

    if g.globalDepth >= g.maxGlobal {
        g.recordShed("listener_full", src)
        return false
    }
    depth, exists := g.perExporter[src]
    if !exists && len(g.perExporter) >= g.maxExporters {
        g.recordShed("exporter_table_full", src)
        return false
    }
    if depth >= g.maxPerExporter {
        g.recordShed("exporter_quota", src)
        return false
    }

    g.perExporter[src] = depth + 1
    g.globalDepth++
    return true
}
```

When a worker finishes decoding a datagram, it calls `Release(src)` (deleting the map key when the exporter's counter returns to zero so idle peers don't occupy cardinality slots). Simple, deterministic, zero-drama backpressure.

---

## 2. Zero-SDK AWS SigV4: Why a 150-Line Signer Beats a 40 MB Cloud Dependency Tree

If you maintain lightweight Linux appliances or minimalist Go daemons, adding a dynamic DNS provider like Amazon Route 53 triggers a familiar temptation: pull in the official multi-module AWS SDK. Suddenly your clean static binary swells by tens of megabytes, your `go.sum` explodes with transitive packages, and every Dependabot cycle turns into a dependency treadmill—all just to issue **two XML HTTP requests**.

When the surface area is tiny and the wire protocol is rock-stable (Route 53's `2013-04-01` API hasn't broken compatibility in over a decade), hand-rolling a stdlib-only **AWS Signature Version 4 (SigV4)** signer is dramatically cleaner, faster to audit, and easier to keep supply-chain airtight.

The entire signing derivation is a crisp four-step `HMAC-SHA256` cascade using nothing outside Go's `crypto/hmac`, `crypto/sha256`, and `net/http`:

```go
func deriveSigningKey(secret, dateStamp, region, service string) []byte {
    kDate := hmacSHA256([]byte("AWS4"+secret), dateStamp)
    kRegion := hmacSHA256(kDate, region)
    kService := hmacSHA256(kRegion, service)
    return hmacSHA256(kService, "aws4_request")
}
```

Pair that signer with an idempotent **list-compare-UPSERT** state machine:
1. Query `GET /2013-04-01/hostedzone/{id}/rrset?name=...&type=A` (`ListResourceRecordSets`).
2. Compare the live `ResourceRecord` IP against the newly observed WAN address.
3. **If unchanged**: return immediately with **zero write API calls** (no noisy Route 53 change batches, no unnecessary rate-limit burn).
4. **If changed**: issue a single `POST /2013-04-01/hostedzone/{id}/rrset/` `UPSERT` batch at `TTL 300`, hashing the XML body with SHA-256 and signing `host;x-amz-content-sha256;x-amz-date`.

![Side-by-side architecture diagram comparing Per-Exporter Fair UDP Ingest Queuing and the Zero-SDK AWS SigV4 Dynamic DNS pipeline](/img/2026-11-29-udp-fair-queue-and-sigv4.svg)

---

## 3. Multi-Agent Runtime Hygiene: Delete the Fiction, Lock Down Telemetry, Survive the Rename

Working heavily with multi-agent developer tooling and model routers exposes a subtle form of architectural rot: **optimistic scaffolding that looks real in unit tests but lies at runtime.** Four concrete hardening patterns stood out in sharp relief over the last 24 hours:

### Delete Simulated Harnesses Immediately
Nothing creates nastier production confusion than a "simulated" execution adapter sitting inside a live router—code that never spawns a subprocess or touches a file, yet synthesizes plausible-looking diff templates, fabricated `tool_calls`, and arithmetically invented token counts. When an integration is only a placeholder fiction, **delete it completely** (even if it costs 400+ lines of code and 17 files). A crisp `unsupported provider` error is infinitely better than a hallucinated success response.

### Enforce Hard Telemetry Kill-Switches & Single Construction Sites
Modern agent frameworks love enabling OpenTelemetry or anonymous phone-home beacons by default—sometimes reading environment variables at import time before application config even loads. Treating privacy and determinism as Phase-0 release gates requires three invariants:
- **Idempotent Telemetry Kill-Switch**: Force-set opt-out flags (`OTEL_SDK_DISABLED=1`, framework-specific disable toggles) inside an explicit early-boot helper before any agent SDK is imported or instantiated, overriding ambient shell values and returning prior state cleanly for tests.
- **Single Construction Site**: Funnel every agent/orchestrator creation through one audited factory so telemetry flags, sandbox limits, and memory roots can never be bypassed by an ad-hoc call site.
- **Per-Project Memory Isolation**: Scope persistent agent memory stores per project/workspace path rather than sharing a global home-directory blob, eliminating cross-repository context bleed.

### Anatomy of a 1,350-File Clean-Break Package Rename
When a community fork matures into its own distinct project, half-renaming it (leaving old package directories, `OLD_PREFIX_*` environment variables, or stale build-time defaults inside a Rust/Tauri desktop wrapper) guarantees endless papercuts. A clean-break rename succeeds when treated as an atomic, mechanically verified checklist:
1. Rename package directories, class hierarchies, environment prefixes, and console entrypoints (`long-name` + short CLI alias) in one coherent pass.
2. Synchronize **all three copies** of pinned runtime version specs across desktop wrappers (`main.rs`, `build.rs` compile-time defaults, and release CI fallbacks).
3. Watch for **lazy-import vs. `mock.patch` traps**: if tests patch module attributes (`pkg.mcp.server.ClientSession`), lazy-only imports inside functions will break dozens of unit tests with `AttributeError` unless module-level bindings remain exposed.
4. Fix subpath documentation links when hosting static docs under `/docs/` so link-checkers don't blow up on root-relative navigation paths.

### Real Migrations vs. Stale Dependency Bumps
Automated dependency PRs are great until three of them drift out of sync or propose a major version jump that silently breaks the build. Rather than clicking merge on stale bot branches, re-applying bumps freshly onto `main` with a single pinned package-manager lockfile—and executing real migrations (like upgrading **Tailwind CSS v3 → v4** properly with `@tailwindcss/postcss` instead of a broken version-only bump)—keeps CI green and diffs readable.

---

## 4. Socket-Layer SSRF Defense on Linux: Collapsing DNS Validation into `connect(2)`

Most SSRF defenses start out as a string check on a URL—and fail the moment a real attacker introduces a `TTL=0` DNS rebinding server, an HTTP `302` redirect to `http://169.254.169.254/`, or an exotic IPv6 transition address.

The core vulnerability is **Time-of-Check to Time-of-Use (TOCTOU)**: if your application calls `net.LookupIP()` or `dns.lookup()` to verify a hostname and *then* passes the original URL string to an HTTP client, the client performs a second lookup—and the attacker swaps the answer from a benign public IP to a cloud metadata endpoint in the millisecond between them.

Even more devious are **IPv6 transition and special-purpose range blind spots**. Standard library helpers like `netip.Addr.IsPrivate()` intentionally track RFC 1918/4193, which means they return **`false`** for:
- **CGNAT (`100.64.0.0/10`)** — including cloud metadata services like `100.100.100.200`
- **Cloud WireServer / IMDS** (`168.63.129.16`, `169.254.169.254`)
- **IPv4-mapped IPv6 (`::ffff:169.254.169.254`)** — silently routed straight to IPv4 on dual-stack Linux kernels
- **NAT64 (`64:ff9b::/96`, `64:ff9b:1::/48`)**, **6to4 (`2002::/16`)**, and **Teredo (`2001:0000::/32`)** — all of which embed arbitrary IPv4 targets inside seemingly "global" IPv6 addresses!

Closing the gap requires a three-layer defense:
1. **Atomic Socket-Pinned Dialing**: Resolve the hostname *inside* `DialContext` (or validate the exact `sockaddr` inside `net.Dialer.Control`), unpack every IPv4-embedded IPv6 transition prefix recursively, reject non-global targets, disable or re-validate every HTTP redirect hop, and dial the validated literal IP directly.
2. **Bounded Response Reads**: Cap response body streams before JSON parsing so a hostile endpoint cannot trigger an OOM via an endless chunked stream.
3. **Ring-0 Host Backstop**: Because application wrappers never govern spawned subprocesses (`curl`, `git`, headless browsers) or early-boot daemons, enforce an `nftables` egress wall plus eBPF `cgroup/connect4` / `cgroup/connect6` hooks blocking link-local metadata endpoints directly in the kernel.

---

## 5. Unprivileged Updater CI Sandboxes & Schema-Verified Threat-Intel Graphs

Two more infrastructure themes rounded out the systems side of the day:

### Testing Root Firmware Updaters Without Root in CI
Firmware and OS updaters are famously scary to refactor because they mutate `/usr/local/bin`, boot snapshots (ZFS / Btrfs), and service units as `root`. Leaving them untested until a live rollout is a recipe for bricked boxes.

The clean solution is splitting verification into **two complementary CI jobs**:
- **Path-Rewritten Temp-Dir Sandbox**: Rewrite hardcoded system paths inside a temporary directory so a fast shell unit-test suite runs on standard unprivileged GitHub Actions runners with zero heavy toolchains. Bonus CI gotcha discovered in the trenches: `cp -a` inside unprivileged container workspaces can trip over ownership/xattr preservation where portable `cp -r` succeeds cleanly!
- **Linux Namespace Simulation Harness**: Run end-to-end rollback, lockfile contention, and fail-closed CLI invariants (for example, requiring an explicit `--version` argument on every updater path so a bare invocation can never stage an artifact while skipping version-stamp writes) inside isolated mount/user namespaces on every PR.

### Schema-First Threat Intelligence Graph Integration
When integrating an external threat-intelligence platform (such as STIX 2.1 / OpenCTI via GraphQL) across four slices—ingestion engine, CLI + MCP tools, web dashboard, and Helm deployment charts—never trust secondhand issue summaries for field names or auth flows. Verifying every query, mutation, and environment variable directly against the upstream GraphQL schema and official deployment manifests upfront eliminates days of silent runtime mismatches.

---

## 6. Crossing `152 / 152`: Scaling a 2D Skeletal Rigging & Shader Pipeline with Headless QA

Finally, on the creative-engineering side of the workbench, a multi-day 2D graphics architecture sprint crossed the **100% finish line (`152 / 152` painted animated entities)**.

Scaling hand-painted 2D art across more than 150 distinct creatures, towers, avatars, and traps usually hits a brutal combinatorial wall: either you draw thousands of frame-by-frame sprite sheets (months of labor and gigabytes of VRAM) or you write 150 bespoke animation scripts that rot every time a shader changes.

![Isometric procedural 2D skeletal rigging workstation showing six distinct watercolor-and-ink fantasy body archetypes overlaid with luminous golden bone hierarchies and shader halos](/img/2026-11-29-2d-skeletal-rigging-atelier.jpg)

The architecture that broke the combinatorial wall rests on three cleanly decoupled ideas:

1. **Convention-Based Dynamic Asset Auto-Discovery**: Drop a freshly sliced, alpha-cutout PNG into the sprite directory and the engine automatically discovers it at load time—falling back seamlessly to procedural vector rendering for any unit still awaiting artwork. Adding the final 70 painted assets required **zero per-unit glue code**.
2. **Six Body-Archetype Procedural Skeletal Rigs + GPU Secondary Motion**: Instead of rigging 152 units individually, map every entity to one of **six parameterized 2D skeletal archetypes**—*Quadruped, Biped/Construct, Avian, Serpentine, Critter/Arthropod, and Winged Colossus*—each driven by lightweight per-species profile data (joint anchors, stride cadence, wing-flap phase, attack recoil). Layer four focused 2D shaders on top (*rim lighting, organic foliage/body sway, wing flutter, and ground-trap energy pulses*) to give flat watercolor cutouts rich spatial presence.
3. **Headless Contact-Sheet Visual Regression Testing**: Visual art bugs (shifted neck pivots, lingering alpha halos, clipped shader bounds) are invisible to ordinary unit tests. Writing a headless Godot capture tool that automatically renders multi-phase motion strips for each body family plus full day/night stress scenes into contact sheets turned art QA into a repeatable, diffable engineering pipeline—paired with automated gameplay and animation overhaul test suites.

![Architecture diagram comparing the Auto-Discovery 2D Skeletal Rigging and Headless QA Pipeline alongside Unprivileged Updater CI Sandboxing and Zero-TOCTOU Socket Isolation](/img/2026-11-29-2d-rig-and-ci-sandbox-pipeline.svg)

---

## Engineering Takeaways Cheat Sheet

| Domain | The Trap | The Durable Fix |
| :--- | :--- | :--- |
| **UDP Telemetry** | One shared queue lets a single noisy exporter starve the fleet. | Two-level caps (`1024`/listener, `128`/exporter, `256` tracked) + drop-newest + rate-limited shed logs. |
| **Cloud DDNS** | Dragging in a 40 MB cloud SDK for two XML endpoints. | ~150-line stdlib AWS SigV4 HMAC cascade + idempotent `list-compare-UPSERT` (`TTL 300`). |
| **Agent Runtimes** | Simulated stub harnesses & ambient SDK telemetry leaks. | Delete fake adapters completely; enforce early-boot telemetry kill-switches & single factories. |
| **Fork Renames & CI** | Partial renames, stale bot bumps, and untested root updaters. | Clean-break renames across CLI/desktop/docs; fresh lockfile rollups; unprivileged sandbox + namespace CI. |
| **SSRF Defense** | Pre-flight URL/DNS checks defeated by rebinding & IPv6 transition prefixes. | Atomic socket-pinned dialing + recursive IPv6 prefix unpacking + Ring-0 `nftables`/eBPF backstop. |
| **2D Game Art at Scale** | Hand-wiring 150+ bespoke animation scripts. | Auto-discovery sprite registry + 6 body-archetype procedural rigs + headless contact-sheet QA. |

---

## Closing Thought

Whether you are bounding a UDP socket against a spoofed telemetry flood, deleting a dishonest mock harness out of an AI router, or verifying 152 painted 2D creatures on a headless contact sheet, great systems engineering keeps coming back to the same quiet discipline: **make invalid states unrepresentable, bound every resource, and let automated harnesses prove the invariants before a single byte hits production.**

*(Draft ready for review & editing — preview locally with `SHOW_DRAFTS=true pnpm run dev`, or publish when ready via `./publishdraft fair-queues-stdlib-sigv4-socket-walls-and-152-skeletal-rigs` after flipping `published: true`.)*
