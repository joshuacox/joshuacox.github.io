---
title: "Swapping Engines Mid-Flight: 4-Phase libvirt UKI Migration, Linux udp_lib_get_port() Collisions, Re-Signed Multi-Repo Docs, and Containers That Work Beyond Boot"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - virtualization
  - networking
  - security
  - kubernetes
  - docker
photo_url: /img/2026-12-07-swapping-engines-mid-flight-banner.jpg
description: "A 24-hour systems-engineering dispatch: shipping a 4-phase virtualization stack (virt-manager editor, opt-in libvirt runtime, live migrator, and Hosted Edge UKI VM 100 on libvirt with proxy-drop recovery and Node 22 test serialization); dissecting Linux net/ipv4/udp.c udp_lib_get_port() EADDRINUSE collisions, AF_PACKET cBPF BPF_MSH taps, and NETLINK_SOCK_DIAG introspection; unifying multi-repo MDX docs across SHA-1/SHA-256 submodules with fail-closed checksum re-signing; enabling real Velero NFS CSI snapshots and Spin OCI ['/'] entrypoints; and hardening Docker beyond boot plus 19 API routes where JSON parsing ran ahead of auth."
---

Swapping an engine while the plane is still climbing is where clean abstractions earn their keep—or fall apart in public.

You replace a raw QEMU flag launcher with `libvirt` XML, only to realize your Unified Kernel Image (`UKI`) gateway injects `fw_cfg` metadata, `devnodes.cpio` initrds, and multi-queue `vhost` NICs that `libvirt` won't accept unless every boot asset is staged inside a private airlock directory. You isolate a virtual bridge helper `dnsmasq` with `SO_BINDTODEVICE`, and an authoritative `kea-dhcp4` server on a completely unrelated physical interface still crashes with `EADDRINUSE` inside `net/ipv4/udp.c`. You extract documentation into its own repo to keep a monorepo lean, and immediately run headfirst into SHA-256 vs. SHA-1 git submodule hashing, depth-1 CI checkout pointers, and the zero-trust rule that release pipelines must recompute checksums rather than trusting upstream artifacts blindly. Even containers and API handlers play the same trick: a Docker image that passes `docker run` health checks can still `EISDIR` on `.env` or ship zero app catalogs, and an API route that runs `req.json()` before `authorizeRequest()` gives unauthenticated callers a free parser attack surface.

Over the past 24 hours across five engineering tracks, every track tackled one question: **how do you swap engines, sockets, docs pipelines, storage snapshots, and container runtimes mid-flight without losing cryptographic trust or lying about what actually works?**

![24-Hour Systems Engineering Pulse for Dec 6 to Dec 7, 2026 covering 4-phase libvirt and Hosted Edge UKI migration, Linux udp_lib_get_port socket collisions and NETLINK_SOCK_DIAG, re-signed multi-repo MDX docs CI, real Velero CSI snapshots and Spin OCI entrypoints, and beyond-boot Docker plus 19 auth-before-parse API fixes](/img/2026-12-07-systems-pulse-radar.svg)

---

## 1. Swapping Hypervisors Without Blinking: 4-Phase `libvirt`, Hosted Edge UKI & `v0.18.1` Polish

Over in **`axonwall/axonwall`**, a four-phase virtualization rollout carried the VM stack from native QEMU command-line generation all the way to running the **Hosted Edge UKI (`VM 100`)** cleanly under **`libvirt`**—while shipping **`v0.18.0` (`87be06ed`)** and **`v0.18.1` (`f6044b75`)** alongside UI, theme, and CI stability fixes.

![Isometric cutaway illustration of a dual-bay Linux hypervisor engine transferring a glowing cyan-and-gold Unified Kernel Image core across light rails into an illuminated libvirt domain bay connected to braided turquoise optical conduits and an amber staged-boot-asset chamber below](/img/2026-12-07-libvirt-uki-hypervisor-cutaway.jpg)

| Phase / Commit | Scope (`+ / -`) | Key Architectural Mechanism |
| :--- | :---: | :--- |
| **Phase 1: `virt-manager` Editor (`6c6d460c`)** | `+2,118 / -70` | Opt-in VM hardware editor plugin (`/compute/vms/[vmid]`) covering vCPU topology, NIC queues, disks, and boot order without breaking native QEMU workflows. |
| **Phase 2: Opt-In `libvirt` Backend (`39d3d2d7`)** | `+1,726 / -73` | Adds `virt_libvirt.go` (`BuildLibvirtDomainXML`) with deterministic RFC 4122 v5 UUIDs, OVMF firmware discovery, and fail-closed `validateLibvirtSupportedSpec()` rejecting unsupported flags. |
| **Phase 3: Live Runtime Migrator (`1e6adae2`)** | `+843 / -6` | Implements `MigrateVMRuntime()` across daemon, API, CLI, and UI (`native ↔ libvirt`), intentionally keeping `VM 100` fenced on native runtime until UKI `fw_cfg` support landed. |
| **Phase 4: Hosted Edge UKI on `libvirt` (`2447f576`)** | `+509 / -105` | Lifts the `VM 100` fence: translates direct `<kernel>`/`<initrd>`/`<cmdline>`, emits `<sysinfo type="fwcfg">` entries, stages private boot blobs inside per-VM `/run/libvirt/qemu/axonwall-edge-<vmid>/`, and wires multi-queue `vhost` NICs. |
| **Console & `v0.18.1` Polish (`2d1a84b2`–`7b046a81`)** | `+1,939` | Dedicated `/compute/hosted-edge` console (`+1,769`), proxy-drop apply recovery, Tailwind v4 light-mode tokens (`43206fc9`), browser-safe NUT hashing (`78a0ab1f`), and Node 22 `node:test --test-concurrency=1` serialization (`7b046a81`). |

### Four Subtle Real-World Bugs Caught Along the Way

1. **Reverse-Proxy Connection Drops During Long Applies (`282a15df`):** Saving Hosted Edge settings can restart networking or proxy listeners mid-flight, dropping the browser's in-flight HTTP response right after the backend already committed! Instead of throwing a false failure banner, the UI now catches transient network disconnects, polls the settings endpoint briefly to read the new state fingerprint, and confirms whether the apply actually landed.
2. **Tailwind v4 `text-white` Overriding Light Themes (`43206fc9`):** Moving to Tailwind v4 CSS tokens exposed two UI traps: `text-white` utility classes stayed unreadable on light themes until scoped via `html.light :is(...).text-white:not([class*="bg-emerald"])... { color: var(--theme-text); }`, and the theme switcher's outside-click ref lived on the inner dropdown instead of the outer container—so clicking the trigger button while open triggered an instant close-and-reopen loop.
3. **`node:crypto` Leaking Into Browser Bundles (`78a0ab1f`):** Importing `createHash` from `node:crypto` inside `compileNutUps()` broke browser-side compilation of `@axonwall/lib` schemas; replacing it with a pure-JS deterministic `deriveNutMonitorPassword()` helper kept client and server outputs identical with zero Node builtins.
4. **Node 22 `node:test` IPC Deserialization Flake (`7b046a81`):** Running `node --test test/*.test.js` in parallel worker processes on Node 22 tripped an intermittent `Unable to deserialize cloned data` IPC failure in CI; adding `--test-concurrency=1` stabilized the suite cleanly.

---

## 2. Inside `net/ipv4/udp.c`: Asymmetric `sk_bound_dev_if`, `AF_PACKET` cBPF & `NETLINK_SOCK_DIAG`

The symptom was easy to state and hard to see: `dnsmasq` from `lxc-net.service` grabbing `0.0.0.0:67` and breaking `kea-dhcp4-server` while `/proc/net/udp` hid the interface binding. A draft kernel-level deep dive over in **`Tekromancy/blog`** (`e2b504d`, **636 lines**) verified every conflict combination inside an isolated `unshare -r -n` network namespace, with the conflict clause confirmed identical in the Linux `7.2` source, while **`axonwall/axonwall`** (`3c0bff20`) permanently masked `lxc-net.service` (`systemctl mask --now lxc-net.service` + `USE_LXC_BRIDGE="false"`).

![Dual-panel engineering diagram showing the 4-phase libvirt and Hosted Edge UKI rollout on the left and the verified Linux kernel udp_lib_get_port bind matrix, RX hook stack, and NETLINK_SOCK_DIAG wire layout on the right](/img/2026-12-07-libvirt-phases-and-udp-matrix.svg)

### Why `0.0.0.0%br0:67` Breaks `198.51.100.1:67` (`udp_lib_get_port()`)

Even when `dnsmasq` attaches `SO_BINDTODEVICE="lxcbr0"` (`sk2->sk_bound_dev_if = 2`) and `SO_REUSEADDR = 1`, binding a **completely different unicast IP (`198.51.100.1:67`)** without `SO_BINDTODEVICE` (`sk->sk_bound_dev_if = 0`) and without `SO_REUSEADDR` fails with **`-EADDRINUSE`** inside `net/ipv4/udp.c`:

```c
/* Inside kernel udp_lib_get_port() conflict check (net/ipv4/udp.c):
 * 1) Wildcard sk2->sk_rcv_saddr == 0 matches EVERY unicast IP in ipv4_rcv_saddr_equal().
 * 2) Device isolation is SYMMETRIC: if EITHER socket has sk_bound_dev_if == 0,
 *    the kernel treats their interface scopes as overlapping!
 * 3) SO_REUSEADDR is BIDIRECTIONAL: requires sk->sk_reuse && sk2->sk_reuse. */
bool dev_overlaps = (!sk2->sk_bound_dev_if || !sk->sk_bound_dev_if ||
                     sk2->sk_bound_dev_if == sk->sk_bound_dev_if);
```

And why does `dnsmasq` bind `0.0.0.0:67` in the first place instead of `192.0.2.1:67`? Because `DHCPDISCOVER` packets arrive addressed to **`255.255.255.255:67`**, and Linux's `__udp4_lib_lookup()` refuses to deliver limited broadcasts to a unicast-bound `AF_INET` socket.

![Isometric cutaway illustration of a Linux kernel networking stack showing an amber-crimson wildcard socket orb sparking inside a hexagonal port hash reactor, bypassed overhead by a sleek emerald-cyan AF_PACKET light conduit and scanned below by a violet Netlink telemetry probe](/img/2026-12-07-udp-demux-netlink-citadel.jpg)

### Two Critical Takeaways for Multi-Daemon Routers

- **`AF_PACKET` + cBPF Runs *Before* `nftables` `chain input`:** Enterprise DHCP engines like ISC Kea (`PktFilterLPF`) tap `255.255.255.255:67` via `AF_PACKET` `SOCK_RAW` + `SO_ATTACH_FILTER` cBPF (using `BPF_LDX | BPF_B | BPF_MSH` at offset `14` to step past variable IPv4 `IHL` headers) paired with a unicast `AF_INET` fallback socket (`198.51.100.1:67`) so renewing clients don't trigger kernel `ICMP Type 3 Code 3` (`Port Unreachable`) storms. Crucially, `ptype_base` (`AF_PACKET`) taps packets **before `table inet input`** runs—meaning `nftables` `input` rules cannot firewall `AF_PACKET` DHCP servers; you must filter at **XDP / `tc` / `chain ingress`** or inside cBPF itself.
- **`NETLINK_SOCK_DIAG` Beats `/proc/net/udp` Blindness:** `/proc/net/udp` omits `sk_bound_dev_if` completely, making `0.0.0.0%lxcbr0:67` indistinguishable from global `0.0.0.0:67`. Querying binary **`NETLINK_SOCK_DIAG` (`SOCK_DIAG_BY_FAMILY = 20`)** reads `idiag_if` straight from `struct inet_diag_msg` payload offset `+40` in microseconds—and keeping **`net.ipv4.udp_l3mdev_accept = 0`** prevents VRF-isolated daemons from leaking back into the global `udp_table`.

---

## 3. Multi-Repo Docs Supply Chain: Thin MDX, SHA-1 vs. SHA-256 Submodules & Zero-Trust Re-Signing

Refactoring documentation out of a monorepo sounds trivial until git hash algorithms, Next.js `tsconfig` globs, and cryptographic release signing enter the chat. Over the past 24 hours, **`axonwall/docs`**, **`axonwall/axonwall.com`**, and **`axonwall/axonwall`** executed a coordinated four-part migration:

1. **Thin MDX Renderer (`axonwall.com` PRs #2–#4, `-11,426` TSX lines):** Replaced 30 duplicated TSX doc pages with **33 thin route wrappers** importing `@docs/content/docs/*.mdx` from the `axonwall/docs` submodule (plus `nav.yaml`-driven sidebars), added `docs` to `tsconfig.json` `exclude` so root type-checking doesn't choke on submodule `mdx/types`, and pinned the submodule pointer to the tip of `docs` `main` so shallow `depth=1` CI clones never fail with `couldn't find remote ref`.
2. **Pruning Duplicated Monorepo Guides (`axonwall/axonwall` PR #259, `-1,511` lines):** Removed the four legacy Markdown operational guides from the monorepo and repointed links to the canonical MDX portal.
3. **The Cross-Hash Submodule Guard (`axonwall/axonwall` `3c0bff20`):** When a nested submodule uses SHA-1 while the parent or tooling interacts across SHA-256 boundaries, `git status` and `git add -A` inside release automation can error with `cannot add a submodule of a different hash algorithm`. Filtering nested git operations with `:!docs` while preserving pre-staged gitlink updates kept automated releases flowing cleanly:

```bash
# Exclude the nested docs submodule from status/add -A to avoid
# cross-hash errors ("cannot add a submodule of a different hash algorithm"),
# while still committing pre-staged docs gitlink updates:
if [ -n "$(git -C "${REPO_ROOT}/axonwall.com" status --porcelain -- ':!docs')" ] || \
   ! git -C "${REPO_ROOT}/axonwall.com" diff --cached --quiet; then
  git -C "${REPO_ROOT}/axonwall.com" add -A -- ':!docs'
  git -C "${REPO_ROOT}/axonwall.com" commit -m "chore(release): prepare docs and release notes"
fi
```

4. **Zero-Trust Offline Docs Bundle Re-Signing (`axonwall/docs` PR #1, `axonwall/axonwall` PR #260 — and PR #261, closed as superseded):** `axonwall/docs` CI now builds `axonwall-docs-latest.tar.gz` + `.sha256` on a rolling release, and monorepo PR #260 makes release signing trust no checksum it didn't compute itself: the CI drops any `.sha256` the bundle artifact carries, **recomputes `.sha256` locally** from the tarball it holds, verifies it fail-closed, and signs it with `AXONWALL_RELEASE_SIGNING_KEY` (`openssl dgst -sha256 -sign`)—so the appliance daemon (`plugins_docs.go`) keeps verifying detached `.sha256.sig` files against `/etc/axonwall/release-signing.pub` with zero trust dilution. The twist came the same morning: PR #261, which would have switched the monorepo to *downloading* the prebuilt bundle instead of building it, was closed unmerged — main had already fixed the local bundle build in place (`020de73a`, `d07725bc`), so the monorepo keeps building the bundle locally. The docs bundle CI still publishes its rolling release, but nothing consumes it yet; keeping or removing that workflow is an open call.

![Dual-panel diagram showing the 3-repo zero-trust MDX docs supply chain and RSA re-signing pipeline on the left, and honest Velero CSI snapshots, Spin OCI entrypoints, beyond-boot Docker fixes, and 19 auth-before-parse API routes on the right](/img/2026-12-07-docs-supply-chain-and-honest-ops.svg)

---

## 4. Real Velero CSI Snapshots & Spin OCI `["/"]` Entrypoints (`DeployCoop/vigilant-octo-waffle` PRs #164 & #165)

Remember how PR #163 kept `Velero` `EnableCSI: false` because no `VolumeSnapshotClass` or snapshot-controller existed yet, and flagged that `command: ["/<id>.wasm"]` needed proof against real Spin OCI images? Two surgical follow-up PRs closed both loops honestly:

- **PR #164 (`+2,019 / -65`, merged):** Discovered that the pinned NFS CSI driver (`4.11.0`) already shipped `csi-snapshotter`, and OpenEBS already owned the snapshot CRDs (`openebs-crds.csi.volumeSnapshots.enabled: true`). By flipping `externalSnapshotter.enabled: true` and `customResourceDefinitions.enabled: false` (so two ArgoCD releases never fight over the same CRDs) and tagging `csi-nfs-snapclass` with `snapshot.storage.kubernetes.io/is-default-class: "true"`, Velero `1.18` (`features: EnableCSI`, built-in `velero.io/csi`) gains working CSI snapshots—while plainly scoping documentation to **NFS CSI PVCs only** (no fabricated hostpath backup claims). The same PR also added the `WasmEdge` shim + a real compilable example Wasm module and fixed `buildLocalContainerImage` to fail loudly when `docker` is missing rather than returning `success: true`.
- **PR #165 (`+20 / -2`, `796 pass / 0 fail` orchestrator tests):** Fixed the live Pod manifest entrypoint for `spin registry push` images! Because `containerd-shim-spin` reads the Wasm module directly from the image's OCI `wasm` layer and treats `command` as the Spin runtime entrypoint, passing `command: ["/<id>.wasm"]` was inert; switching to **`command: ["/"]`** aligns all three shims (`wasmtime-spin-v2`, `wasmedge`, and `crun-wasm`).

---

## 5. Making Docker & APIs Honest Beyond Boot (`DeployCoop/vigilant-octo-waffle` PRs #166 & #167)

A container passing `docker run` health checks means nothing if it explodes on a fresh clone. Two batch-remediation PRs hardened the orchestrator's container packaging and HTTP security boundaries:

### Batch E (`PR #166`, `+748 / -40`): Docker Deployment That Works Beyond Boot
1. **Bake Catalog Trees Into Standalone Images:** Added `COPY argo/ charts/ init/ flux/` to the Dockerfile builder stage so standalone CI builds work without compose bind-mounts, while keeping override mounts short-syntax so fresh checkouts don't crash on missing `.init_overrides/` directories.
2. **Kill the Fresh-Checkout `.env` `EISDIR` Trap:** Switched Compose `.env` and `.env.enabler` mounts to `bind.create_host_path: false` (preventing Docker from silently creating directories at missing file paths) and taught `loadProjectConfig` (`readRegularFile()`) to treat directories as absent files.
3. **Refuse Bloated Unrunnable Binaries & Upgrade CI Smoke Testing:** Left the `~78 MB` `k3s` binary out of the unprivileged UID-1000 container (failing cleanly with a typed `"not available in this image"` error in `runCommand`), and upgraded CI from `docker run` to **`docker compose up` + `GET /api/apps`** asserting HTTP `200` and at least one app with `deployable: true`.

### Batch F (`PR #167`, `+1,796 / -235`): 19 Auth-Before-Parse Routes & Anti-Flag Guards
- **Authorize Before Parsing JSON Bodies (19 Handlers):** Audited all 72 API route files (~110 handlers) and reordered **19 handlers** that previously parsed request bodies before calling `authorizeRequest()`, using request cloning where permission metadata depended on the body.
- **Anti-Flag Injection (`assertNotFlag`) & Strict Input Validation:** Rejected dash-led arguments across `k3s`, `helm`, `argocd`, and `flux` wrappers before any process spawn, restricted `POST /api/cluster` strictly to `up` / `start`, enforced IPv4-only `isIpv4Literal` checks for DNS records, tightened redaction to match bare `^key$` without mangling `keyboard`/`monkey`, and revoked the presented cookie session on re-exchange (`authz/session`).
- **Comment-Stripping 72-Route Coverage Matrix:** Upgraded `coverage.test.ts` to strip comments and imports before checking every route against the orchestrator `PERMISSIONS` catalog—snapshotting the entire **72-route permission matrix** so no unprotected endpoint slips in through a comment string.

---

## The Takeaway: Five Rules for Swapping Engines Mid-Flight

1. **Stage private boot assets cleanly when abstracting hypervisors:** Translating raw QEMU flags into `libvirt` XML works smoothly even for `fw_cfg` UKI gateways once boot blobs live inside a per-VM airlock directory—and UI applies need polling recovery when network reloads drop proxy connections.
2. **Respect symmetric `sk_bound_dev_if` rules in `udp_lib_get_port()`:** A `0.0.0.0%br0:67` helper socket still collides with unbound unicast sockets on other bridges; mask unused bridge helpers, keep `udp_l3mdev_accept = 0`, audit bindings via `NETLINK_SOCK_DIAG` (`idiag_if`), and never trust `nftables` `input` alone to firewall `AF_PACKET` taps.
3. **Recompute checksums at the signing boundary:** Splitting MDX docs into an independent repo cleans up monorepo bloat, provided CI excludes cross-hash submodules cleanly (`:!docs`), pins shallow checkout tips, and recomputes `.sha256` before RSA release signing — and when the local build wins over the download, say so and close the losing PR instead of letting both approaches linger.
4. **Verify runtime entrypoints and CRD ownership, not just YAML syntax:** OCI Wasm layers from `spin registry push` execute via `command: ["/"]`, and Velero CSI snapshots require aligning `externalSnapshotter` with existing OpenEBS snapshot CRDs rather than duplicating them.
5. **Test containers on fresh checkouts and authorize before `req.json()`:** Smoke-test `docker compose up` against `GET /api/apps` (`deployable: true`), guard `.env` against Docker's silent `EISDIR` directories, and put `authorizeRequest()` ahead of every body parser.
