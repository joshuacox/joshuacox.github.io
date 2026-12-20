---
title: "When Even root Gets EACCES: Atomic FS_IOC_SETFLAGS Renames, age Credential Handoff, veth eth0 Collisions, NetMuxor v0.2, and PyAV 19 vs. faster-whisper"
published: false
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - security
  - networking
  - cryptography
  - kubernetes
  - go
photo_url: /img/2026-12-20-atomic-ioctl-age-handoff-veth-banner.jpg
description: "A 24-hour systems-engineering dispatch: defeating root-proof EACCES on slot_versions.json with atomic temp-rename plus Linux FS_IOC_SETFLAGS ioctl recovery (edf4f934); shipping zero-plaintext-on-disk age (X25519) credential handoff and WireGuard .age exports (Axonwall PR #336); fixing Hosted Edge cutover ordering, net.ifnames=0 veth eth0 collisions, rollback bridge cleanup, same-origin /netbox/ proxying, SNMP LAN-only nft rules, and 21 Slice-1 security findings across Axonwall v0.23.8-v0.24.0; refining NetMuxor v0.2.0 virtual per-network suffixes and repospec read-only kernel sandboxing; and untangling PyAV 19.1.0 vs. faster-whisper plus LuaJIT 32-bit UUID overflows."
---

Every Linux engineer eventually meets the error that breaks your mental model of UID `0`: **`Permission denied` as `root`**.

Across the past 24 hours—shipping [`axonwall/axonwall`](https://github.com/axonwall/axonwall) **`v0.23.8` → `v0.24.0`** (seven merged PRs **`#336`–`#342`** plus cutover hardening in `6382cd63` and `ca0bd6fe`), advancing [`NetMuxor/NetMuxor`](https://github.com/NetMuxor/NetMuxor) (`v0.2.0` local refinement) and [`axonwall/repospec`](https://github.com/axonwall/repospec) sandboxing, and tracking down two classic runtime traps in Python and LuaJIT—the unifying lesson was refreshingly blunt: **swallowed write errors, hardcoded interface names, and unpinned dependencies always collect interest in production.**

![24-Hour Systems Engineering Dispatch for Dec 19 to Dec 20, 2026 covering atomic FS_IOC_SETFLAGS renames, age X25519 credential handoff, Hosted Edge cutover and veth eth0 collisions, Axonwall v0.24.0, NetMuxor v0.2, RepoSpec sandboxing, and PyAV 19 vs faster-whisper](/img/2026-12-20-systems-engineering-pulse.svg)

---

## 1. When Even `root` Gets `EACCES` — Atomic `FS_IOC_SETFLAGS` Renames (`edf4f934`)

During `0.23.7` / `0.23.8` upgrades, `axonwalld` tried to update `/var/lib/axonwall/slot_versions.json` with an in-place `os.WriteFile(p, data, 0644)` and ignored the error with `_ =`. That call failed with **`EACCES` (`Permission denied`, root included)**, silently leaving `slot_versions.json` stale so every UI card and downgrade check reported the *previous* release as current!

In [`PR #338`](https://github.com/axonwall/axonwall/pull/338) (`edf4f934`), `writeSlotVersionsFile` replaced in-place truncation with a three-step atomic pipeline:
1. Stage contents in a same-directory temp file (`os.CreateTemp(dir, ".slot_versions-*.tmp")`), `Chmod(0664)`, and `Close()`, deferring cleanup on early error.
2. Call `os.Rename(tmpPath, path)` so read-only modes or foreign owners on the old inode never block replacement.
3. If `os.Rename` itself is rejected, assume the remaining root-proof Linux denial—`FS_IMMUTABLE_FL` (`0x10`) or `FS_APPEND_FL` (`0x20`)—clear both via **`FS_IOC_GETFLAGS` / `FS_IOC_SETFLAGS`** `ioctl`, retry the rename **once**, and log failures loudly instead of swallowing them:

```go
func clearImmutableAppendFlags(path string) error {
	const (
		fsIocGetFlags = 0x80086601
		fsIocSetFlags = 0x40086602
		fsImmutableFl = 0x00000010
		fsAppendFl    = 0x00000020
	)
	f, err := os.Open(path)
	if err != nil {
		if os.IsNotExist(err) {
			return nil
		}
		return err
	}
	defer f.Close()
	var flags int32
	if _, _, errno := syscall.Syscall(syscall.SYS_IOCTL, f.Fd(), uintptr(fsIocGetFlags), uintptr(unsafe.Pointer(&flags))); errno != 0 {
		return nil // filesystem does not support inode flags
	}
	if flags&(fsImmutableFl|fsAppendFl) == 0 {
		return nil
	}
	flags &^= fsImmutableFl | fsAppendFl
	if _, _, errno := syscall.Syscall(syscall.SYS_IOCTL, f.Fd(), uintptr(fsIocSetFlags), uintptr(unsafe.Pointer(&flags))); errno != 0 {
		return errno
	}
	return nil
}
```

---

## 2. Zero-Plaintext-on-Disk `age` (X25519) Credential Handoff (`PR #336`)

Handing a newly reset password or WireGuard client config to a teammate shouldn't ever mean pasting plaintext into chat. **[PR #336](https://github.com/axonwall/axonwall/pull/336)** (`f42a0322`, `+1603 / -6` across `11` files) added end-to-end **`age` (X25519, `age-encryption`)** credential handoff:

- **Public Keys Only (`age-recipients.json`, `0600` atomic mirror):** Stores each user's `age1...` recipient key—explicitly **rejecting** pasted `AGE-SECRET-KEY` strings so private keys can never accidentally land on the firewall.
- **Strictly In-RAM Encryption:** When an admin triggers a password reset (excluding `root` so break-glass stays isolated), plaintext exists *only* in server memory while generating a standard `age` v1 sheet decryptable by `age`, `rage`, or `filippo.io/age`. Self-service portal users can also export **`axonwall.conf.age`**.
- **Audit Before Mutate:** Actor, target username, and recipient fingerprint (zero secret material) are audited *before* changing the password; encryption or audit failure leaves the account untouched, and a failed password update discards the ciphertext with a failure audit record.

![Dark isometric hardware cutaway of a faceted sapphire cryptographic vault glowing emerald in suspended upper memory traces above sealed flash slabs beside a titanium cylinder lock releasing an amber pin](/img/2026-12-20-age-x25519-ram-vault-and-ioctl.jpg)

![Technical diagram illustrating edf4f934 atomic temp-rename with FS_IOC_SETFLAGS ioctl recovery on the left and f42a0322 RAM-only age X25519 credential handoff on the right](/img/2026-12-20-atomic-ioctl-and-age-handoff.svg)

---

## 3. Cutover Ordering, `net.ifnames=0` `veth` Collisions, and `v0.24.0`

When a firewall re-architects its own bridges live while hosting an edge router VM, **apply ordering is everything**. Commits **`6382cd63`**, **`ca0bd6fe`**, and **`74f0f4ab`** pinned down four real-world cutover hazards:

- **Deterministic Apply Order (`subsystemApplyPriority`):** `ApplyBundle` now sorts pending subsystem applies explicitly so `Netdev` (`br-wan`/`br-lan`, priority `0`) creates bridges before `Virt` (`VM 100`, priority `1`, now auto-started when enabled) attaches, and `HA` (`Keepalived`, priority `2`) binds only after VM 100 is staged. Rollback calls `cleanupRemovedBridgesOnRollback()` to remove newly added edge bridges absent from last-known-good state.
- **The `vethNs := "eth0"` Collision Under `net.ifnames=0`:** Creating a forwarding-probe veth pair with a hardcoded peer name `"eth0"` collided directly with physical `eth0` on hosts booted with `net.ifnames=0`! `makeProbeInterfaceNames(nowNs)` generates unique `axprobe-*`, `axpv*`, and `axpp*` interface names and cleans up all three:

```go
func makeProbeInterfaceNames(nowNs int64) (nsName, vethHost, vethPeer string) {
	if nowNs < 0 {
		nowNs = -nowNs
	}
	suffix := nowNs % 100000
	return fmt.Sprintf("axprobe-%d", nowNs%1000000),
		fmt.Sprintf("axpv%d", suffix),
		fmt.Sprintf("axpp%d", suffix)
}
```

- **Rounding Out `v0.24.0` (`PR #337`–`#342`, `e3f67f1e`):** Added GHCR login ahead of `cosign` Helm chart signing (`#337`), embedded NetBox via a same-origin **`/netbox/`** reverse proxy with LibreNMS RWX/API bootstrap Job and pinned `25.11.0` (`#338`, `e3f67f1e`), allowlisted `/var/lib/snmp/snmpd.conf` persistent USM credentials and wired LAN-only SNMP `nft` accepts (`#339`, `#341`), removed unused legacy SSSD/Directory helpers (`#340`), landed **21 Slice-1 security hunt fixes** (`#342`: 18 fixed, 3 partial), preserved default LAN rules when domain YAML files are partially initialized (`74f0f4ab`), and synced [`axonwall/axonwall.com`](https://github.com/axonwall/axonwall.com) for `v0.24.0`.

![Dark studio macro photograph of cyan, emerald, and violet fiber-optic conduits converging through a machined titanium multiplexer block over black heatsink fins alongside an isolated warm amber optical bridge](/img/2026-12-20-veth-netns-and-netmuxor-mesh.jpg)

---

## 4. Local Refinements & Classic Runtime Traps (`NetMuxor v0.2`, `repospec`, PyAV `19`, LuaJIT)

Alongside the `v0.24.0` push, four distinct engineering threads across userspace networking, CLI sandboxing, Python wheels, and embedded Lua delivered memorable catches:

1. **`NetMuxor/NetMuxor` `v0.2.0` (local `-race`-verified refinement):** Adds collision-free zero-config virtual per-network suffixes and live peer discovery for connecting to multiple Headscale/Tailscale tailnets simultaneously, with updated command reference docs.
2. **`axonwall/repospec` Hardening (local WIP verification):** Added a read-only kernel sandbox wrapper (`repospec exec -- <cmd...>`) with zero `shell: true` spawns and every function under `packages/repospec/src` kept at `<= 80` lines—passing `23` Vitest suites, `SPEC.md` lint `100/100`, and executable examples.
3. **PyAV `19.1.0` vs. `faster-whisper==1.2.1`:** An unpinned `uv pip install` pulled **`av==19.1.0`**, which silently removed the `metadata_errors` keyword argument expected by `faster-whisper==1.2.1`, breaking speech-to-text decoding everywhere that virtualenv ran. Pinning `av<19` restored transcription instantly.
4. **LuaJIT 32-Bit UUID Overflow (`nvim/init.lua`, local fix):** Generating firewall rule UUIDs inside an embedded LuaJIT TUI with a wide `math.random` range overflowed 32-bit math and tripped schema validation—and embedded `\r\n` inside status messages broke line rendering. Splitting generation into two 24-bit draws and sanitizing status newlines solved both cleanly:

```lua
local msg = (App.status_msg or ""):gsub("[\r\n]+", " ")
local u = string.format("00000000-0000-4000-8000-%06x%06x",
  math.random(0, 0xffffff), math.random(0, 0xffffff))
```

![Technical diagram showing Hosted Edge Netdev to Virt to HA apply priority ordering, net.ifnames=0 veth eth0 collision fix, NetMuxor v0.2 virtual suffixes, RepoSpec sandbox, PyAV 19.1.0 incompatibility, and LuaJIT 32-bit UUID overflow fix](/img/2026-12-20-cutover-veth-and-runtime-traps.svg)

---

## 24-Hour Engineering Scorecard

| Component / Repo | Failure Mode Exposed | Fix / State | Verification |
| :--- | :--- | :--- | :--- |
| **`slot_versions.json` (`edf4f934`)** | Root got `EACCES` on in-place write; `_ =` hid stale version | Same-dir temp+rename + `FS_IOC_SETFLAGS` fallback, loud logging | Merged in `PR #338` (`v0.23.9`) |
| **`age` Handoff (`PR #336`)** | Plaintext password resets / WG configs lacked safe transfer | RAM-only X25519 `.age` encryption, audit-first, rejects private keys | `age-handoff.test.ts` + merged |
| **Cutover & `veth` (`6382cd63`)** | Out-of-order apply; `vethNs := "eth0"` hit `net.ifnames=0` | `subsystemApplyPriority`, `makeProbeInterfaceNames`, rollback cleanup | Regression + probe tests updated |
| **Axonwall `v0.24.0` (`#337`–`#342`)** | SNMP LAN rules, NetBox framing, 21 Slice-1 findings | `/netbox/` proxy, LibreNMS Job, SNMP USM allowlist, 21 fixes | `v0.24.0` tagged & docs synced |
| **Mesh, Sandbox & Traps** | PyAV `19.1.0` kwarg removal; LuaJIT 32-bit UUID overflow | Pin `av<19`; two `%06x` draws; `NetMuxor v0.2` & `repospec exec` | `-race` & `23` Vitest (pre-release) |

## Practical Takeaways

- **Never discard errors on state-beacon files:** If an atomic `os.Rename` still fails as `root`, check Linux `FS_IMMUTABLE_FL` / `FS_APPEND_FL` flags—and always log loudly.
- **Audit before mutating secrets, and never accept private keys in public-key slots:** Reject `AGE-SECRET-KEY` on upload and encrypt strictly in memory so plaintext never touches disk.
- **Never hardcode `"eth0"` in ephemeral network namespaces:** Generate unique `veth` host/peer names when your kernel might boot with `net.ifnames=0`.
- **Pin transitive C-binding wheels like `av`:** Major bumps in FFmpeg bindings (`PyAV 19`) break downstream STT libraries immediately when `uv` or `pip` resolves unpinned ranges.
