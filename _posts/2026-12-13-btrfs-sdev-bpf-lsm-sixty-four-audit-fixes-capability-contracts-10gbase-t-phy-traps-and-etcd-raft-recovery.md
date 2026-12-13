---
title: "Btrfs s_dev vs. BPF-LSM, 64 Audit Fixes Before v0.19.4, Multi-Repo Capability Contracts, the 4-Second 10GBase-T Trap, and etcd/raft Recovery"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - ebpf
  - security
  - networking
  - kubernetes
  - btrfs
photo_url: /img/2026-12-13-btrfs-bpf-lsm-capability-banner.jpg
description: "A 24-hour systems-engineering dispatch: fixing the Linux Btrfs subvolume stat(2) st_dev vs. BPF-LSM inode->i_sb->s_dev mismatch via /proc/self/mountinfo dual-key resolution; remediating 64 confirmed findings across 4 parallel security audit slices before cutting Axonwall v0.19.4; merging a 21,000-line 5-repo Identity/DNS/Mail capability program plus FreeIPA Helm chart and NetMuxor CMake packaging; catching why sleep 3 triggers false NO-CARRIER on 10GBase-T copper heartbeats during live migration; and recovering a corrupted K3s etcd/raft member cleanly."
---

There is a special category of Linux bug that only appears at the boundary between **how userspace thinks a subsystem works** and **what the kernel actually reads out of a struct**. Userspace calls `stat(2)` on a binary living on a Btrfs subvolume and gets an anonymous device ID like `0:28` or `0:38`. Inside the kernel, your BPF-LSM allowlist hook reads `inode->i_sb->s_dev`, gets `0:26`, finds zero matching entries in the eBPF hash map, and fails closed right when a service starts. Meanwhile, down at Layer 1, a direct 10GBase-T copper link takes four seconds to train PAM16 echo cancellation while your diagnostic script gives up after `sleep 3` and swears there is `NO-CARRIER`.

Across the past 24 hours—spanning Linux kernel eBPF allowlists, a 64-finding parallel security audit, a five-repository capability merge (`axonwall/axonwall`, `axonwall/plugins`, `axonwall/charts`, `axonwall/docs`, `axonwall/example_plugins`), `NetMuxor/NetMuxor` CMake packaging, 10-gigabit PHY timing forensics, and Kubernetes `etcd/raft` quorum surgery—the theme was **resolving kernel, compiler, and physical-layer mismatches before they page you twice**.

![24-Hour Systems Engineering Pulse for Dec 12 to Dec 13, 2026 summarizing Btrfs s_dev vs BPF-LSM dual-key fix, 64 security audit fixes ahead of Axonwall v0.19.4, 5-repo capability program plus NetMuxor CMake, and 10GBase-T 4s PHY timing plus K3s etcd/raft quorum recovery](/img/2026-12-13-systems-engineering-pulse.svg)

---

## 1. The Btrfs `s_dev` vs. `stat(2)` Trap Inside Linux BPF-LSM (`lsm_guard.go`)

A fail-closed BPF-LSM guard monitoring `lsm/bpf (BPF_PROG_LOAD)`, `lsm/uring_sqpoll`, `lsm/socket_bind`, and `lsm/bpf_token_create`/`lsm/bpf_token_cmd` keys its executable allowlist map on the kernel pair **`(s_dev, i_ino)`**—specifically `(major << 20) | minor` from `inode->i_sb->s_dev`.

On ext4 or XFS partitions, `syscall.Stat_t.Dev` from userspace `stat(2)` matches `i_sb->s_dev` one-for-one. On multi-subvolume **Btrfs**, however, `btrfs_getattr()` overrides `stat->dev` with the owning subvolume root's own anonymous device (`0:28`, `0:38`, etc.)—inode numbers are only unique *within* a subvolume, so `st_dev` is what lets `find` and `tar -xdev` tell subvolumes apart—while the shared Btrfs superblock queried inside BPF-LSM still holds `0:26`!

![Isometric macro artwork showing a dark obsidian kernel chamber with twin sapphire optical prisms projecting matched emerald verification beams into a golden hexagonal allowlist ring](/img/2026-12-13-btrfs-sdev-ebpf-citadel.jpg)

### Fixing Subvolume Drift with `/proc/self/mountinfo` Dual-Key Resolution

The shipped `ResolveExecutableID()` in `apps/axonwalld/engine/lsm_guard.go` stats the resolved path and trusts that single `(st_dev, i_ino)` pair—which is exactly the pair Btrfs just lied about. The fix, hotfixed on the affected edge node and queued to land upstream, is a dual-key variant, `ResolveExecutableIDs()`, that also registers the superblock device whenever the two diverge, without loosening allowlist enforcement:

```go
func ResolveExecutableIDs(path string) ([]ebpf.LsmGuardLsmExeId, error) {
	resolved, _, st, err := statResolvedExecutable(path)
	if err != nil {
		return nil, err
	}
	statID := ebpf.LsmGuardLsmExeId{
		Dev: KernelDevFromStat(uint64(st.Dev)),
		Ino: st.Ino,
	}
	ids := []ebpf.LsmGuardLsmExeId{statID}
	if mountinfoRaw, mErr := os.ReadFile("/proc/self/mountinfo"); mErr == nil {
		if sbDev, ok := parseMountinfoSuperblockDev(string(mountinfoRaw), resolved); ok && sbDev != statID.Dev {
			ids = append(ids, ebpf.LsmGuardLsmExeId{
				Dev: sbDev,
				Ino: st.Ino,
			})
		}
	}
	return ids, nil
}
```

How `parseMountinfoSuperblockDev()` gets the exact kernel superblock integer right:
1. **Symlink Resolution First:** `filepath.EvalSymlinks()` resolves `/sbin/...` or symlinked toolchains to their backing inode before `stat(2)`.
2. **Octal Unescape + Longest Mountpoint Prefix:** Parses the mount-point field (field `5` in `proc(5)` numbering) of `/proc/self/mountinfo`, decoding octal escapes such as `\040` for spaces via `strconv.ParseUint(..., 8, 8)`, so nested subvolume mounts match the deepest owning mountpoint.
3. **Kernel `new_encode_dev` Bit Packing:** Splits the `major:minor` field (field `3`, e.g. `0:26`—the superblock's device, not the subvolume's) and encodes `(maj << 20) | min`, inserting *both* `(stat_dev, i_ino)` and `(sb_dev, i_ino)` into the eBPF allowlist map whenever they diverge.

*(Operational lesson learned live: upgrading the edge node to a package cut **before** the dual-key fix landed upstream overwrote the locally patched daemon binary and immediately brought the `s_dev` denials back—proving the fail-closed hook worked and reminding us never to let an out-of-band binary hotfix lag behind the next package release.)*

![Dual-panel technical architecture diagram comparing Btrfs subvolume stat(2) vs BPF-LSM i_sb->s_dev dual-key resolution on the left with the 64-finding 4-slice v0.19.4 security audit hardening highlights on the right](/img/2026-12-13-btrfs-sdev-and-audit-hardening.svg)

---

## 2. Four Parallel Audit Slices, 64 Confirmed Findings & Cutting `v0.19.4` (`0e77c8cb`)

Before tagging **`axonwall` `v0.19.4` (`57e2a48b`)**, four parallel read-only audit workers swept the entire monorepo in separate subsystem slices—surfacing **`64` confirmed bugs and security gaps**, all remediated together in **`0e77c8cb`** before shipping:

| Audit Slice | Subsystem Scope | Confirmed Findings | Highlights Remediated (`0e77c8cb`) |
| :---: | :--- | :---: | :--- |
| **Slice 1** | `apps/axonwalld`, `apps/axonwall-satellite`, `apps/axonwall-console` | `15` | Streaming `512 KiB` pgroup kill, `PublicOrigin` SSRF prefix blocks, ReDoS regex guard |
| **Slice 2** | `apps/axonwall` UI & `apps/axonwall-controller` | `13` | Atomic config locking, public looking-glass rate-limit bucket eviction |
| **Slice 3** | `packages/axonwall_lib` & `plugins/` | `22` | `node:path` import removed from `netboot-pxe`, reserved checks, HAProxy SNI/IPv6 |
| **Slice 4** | Helm charts, Dockerfiles & packaging | `14` | Non-root container hardening, Helm Secret handling, observability proxy & collector rules |

Three subtle engineering fixes stood out inside `0e77c8cb`:
- **Cancel-on-Threshold Process Group Killing (`looking_glass.go`):** Previously, `RunLookingGlassQuery()` buffered full stdout/stderr into `bytes.Buffer` and only sliced to `512 KiB` *after* the child exited—meaning a runaway traceroute or BGP table dump could spike RAM first. Wrapping stdout/stderr in a mutex-protected **`limitedOutputWriter`** (`max: 512 KiB + 1`) fires `onExceed() -> cancel()` the instant the threshold trips, while `Setpgid: true` + `syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)` (`WaitDelay: 2s`) tears down the entire process group cleanly.
- **Blocking `4in6`, Zone IDs & Nested-Quantifier ReDoS:** Updated `looking_glass_test.go` to append `"--"` flag terminators to `traceroute` and `mtr` too, reject scoped link-local zone IDs (`fe80::1%eth0`) and IPv4-mapped IPv6 (`::ffff:127.0.0.1`), block `PublicOrigin` probes targeting RFC 1918, loopback, `100.64.0.0/10` CGNAT, or `198.18.0.0/15`, and strip spaces from `lgAsPathRe` while testing nested-quantifier ReDoS strings (`^(64512+)+$`).
- **Client Bundle Purity:** Removed the `node:path` import from `netboot-pxe`'s compile entry (`axonwall/plugins` `8beac084`)—a Node builtin has no business in code webpack bundles for the browser, and the import alone was enough to break client bundling.

---

## 3. Five-Repo Capability Program & `NetMuxor` CMake Packaging

Meanwhile, the multi-repository **Identity / DNS / Mail Capability Program** landed simultaneously across five public GitHub repositories:

- **`axonwall/axonwall` (`PRs #290–#292`):** The monorepo half landed in **`#290`** (**`+16,503 / -308` across `104` files**), followed by **`#291`** advancing the `plugins` submodule pin to `7508f91` and **`#292`** auditing README and release capability references.
- **`axonwall/plugins` (`PRs #1–#2`):** **`#1`** added declarative **`provides` / `conflicts`** plugin capability contracts (`+1,682 / -29`, `19` files), shipping `dns-authority` (authoritative-only BIND9 with Kea D2 dynamic updates) and `mail-gateway` (submission, DKIM, and relay); **`#2`** audited the catalog and contract against the merged plugins.
- **`axonwall/charts` (`PRs #1–#2`):** **`#1`** bootstrapped the public Helm repository (`+1,826`, `42` files) with the **`FreeIPA` chart at `0.1.0`** (spike-gated runtime deployment; `0.1.1` after **`#2`**'s documentation audit), alongside matching documentation audits in **`axonwall/docs#3`** (`+526 / -7`) and **`axonwall/example_plugins#3`** (`+276 / -32`).
- **`NetMuxor/NetMuxor` (`PR #2`):** Merged a clean **CMake build/install pipeline** (`+172 / -3` across `6` files) standardizing `/usr/local/bin` installation.

![Dual-panel architecture diagram showing the 5-repo Identity, DNS, and Mail capability program plus NetMuxor CMake packaging on the left, and the 4-second 10GBase-T PHY training timeline plus K3s etcd/raft recovery playbook on the right](/img/2026-12-13-capability-graph-phy-and-raft.svg)

---

## 4. The 4-Second `10GBase-T` PHY Trap During Live Hypervisor Migration

Hardware links love lying to impatient bash one-liners. When cabling a direct point-to-point **10GBase-T (`IEEE 802.3an`)** copper interconnect between two virtualization hosts for zero-switch HA firewall heartbeats and `conntrackd` state sync, running a standard probe like:

```bash
ip link set <iface> up && sleep 3 && ip -br link show <iface>
```

returned **`NO-CARRIER`**, making it look like the cable was unplugged or patched to the wrong bay!

Synchronized `journalctl -k` link-transition timestamps across the hypervisor hosts told the real story:
1. Unlike optical SFP+ links (which declare carrier in milliseconds once laser RX power locks), **10GBase-T copper auto-negotiation + PAM-16 DSP echo/NEXT/FEXT cancellation takes ~4 seconds** to train. Polling at `t = 3s` fires literally one second before physical-layer link-up!
2. Once the bridge interface came up with zero STP delay (`bridge-stp off`, `bridge-fd 0`), both peers locked cleanly at **`10000Mb/s` (`LOWER_UP`)**, and live-migrated firewall virtual guests established bidirectional HA heartbeat traffic across the direct copper link at **`0.29–0.38 ms` RTT** with `0%` packet loss.

![Isometric macro hardware artwork of two brushed aluminum server blades linked by a glowing braided copper 10-gigabit cable pulsing amber above a five-node emerald glass quorum ring](/img/2026-12-13-10gbase-t-copper-and-raft-quorum.jpg)

---

## 5. Clean Recovery When an Embedded K3s Server Panics in `etcd/raft` (`status=2/INVALIDARGUMENT`)

Completing the datacenter recovery story: after an abrupt node reboot, a **K3s `v1.32.3+k3s1`** control-plane member crash-looped inside `go.etcd.io/etcd/raft/v3.(*raft).Step` (`status=2/INVALIDARGUMENT`) while holding a corrupted local Raft WAL/snapshot—leaving that node `NotReady` despite healthy peers holding quorum.

Here is the clean, repeatable quorum-first recovery sequence:
1. **Evict Before Restart:** Query etcd members from a healthy surviving control-plane peer and remove the broken peer's stale `<member-id>` *before* rebooting it back into quorum.
2. **Preserve & Reset Local Raft State:** Back up `/var/lib/rancher/k3s/server/db/etcd` off to an archive path on the affected server so forensic state isn't lost, then restart `k3s.service` so it bootstraps fresh Raft logs from the elected leader.
3. **Recycle Dangling Worker Workloads:** Clear stale image-registry proxy exclusions and force-delete stuck terminating or `CrashLoopBackOff` pods (`svclb`, storage controllers, stale Helm hook jobs) so Kubernetes controllers schedule healthy replacements—bringing **all cluster nodes back to `Ready`** and pods to **`1/1 Running`**.

---

## Closing Thought

Btrfs synthetic subvolume `st_dev` numbers vs. `inode->i_sb->s_dev`. A `sleep 3` script outrunning `IEEE 802.3an` 4-second copper DSP training. A stdout buffer letting children exhaust heap before truncation fires. Nearly every hard operational failure today came from trusting an abstraction's happy-path summary instead of checking the real state machine underneath.
