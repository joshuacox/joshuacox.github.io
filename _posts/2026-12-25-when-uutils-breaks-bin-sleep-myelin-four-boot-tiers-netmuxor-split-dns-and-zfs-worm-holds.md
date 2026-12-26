---
title: "When uutils Breaks /bin/sleep, Myelin's Four Boot Tiers, Split-DNS, and ZFS WORM Holds"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - go
  - zfs
  - networking
  - dns
  - security
photo_url: /img/2026-12-25-uutils-myelin-splitdns-zfs-worm-banner.jpg
description: "Four sharp systems-engineering stories from the past 24 hours: why copying /bin/sleep breaks on Rust uutils-coreutils (plus a /run tmpfs VM trap), Myelin's deterministic 4-tier boot classifier in pure Go, NetMuxor v0.3.0 hand-rolled split-DNS, and ZFS WORM snapshot holds plus diff-first agent harnesses."
---

Copying `/bin/sleep` to a temporary filename used to be the laziest, safest way in Linux to fake a long-running daemon in a unit test. Then Rust `uutils-coreutils` showed up and asked, politely, what on earth `dummy-daemon` is supposed to be.

That multicall surprise kicked off a fun 24 hours spanning a new pure-Go bare-metal provisioner, hand-rolled split-DNS with zero new dependencies, kernel-enforced ZFS WORM backups, and a reminder that exit code `0` doesn't mean an agent actually edited a file.

![Overview of four stories: Rust uutils breaking renamed /bin/sleep plus tmpfs /run VM seeds, Myelin's four-tier boot classifier, NetMuxor v0.3.0 split-DNS, and ZFS WORM snapshot holds plus diff-first harnesses](/img/2026-12-25-systems-engineering-pulse.svg)

---

## 1. When Rust `uutils-coreutils` Breaks `/bin/sleep` (and a `/run` `tmpfs` Trap)

In [`axonwall/axonwall`](https://github.com/axonwall/axonwall), `TestCompanionSupervisorLifecycle` copied `/bin/sleep` to a file named `dummy-daemon` to test daemon supervision without needing `/bin/sh`. That passed cleanly on GNU coreutils—then blew up on Ubuntu 24.04+, where `/bin/sleep` is a Rust `uutils-coreutils` multicall binary that inspects `argv[0]` and exits with `unknown program 'dummy-daemon'`.

The fix (`d45a8606`) replaces the copied binary with a tiny three-line Go sleeper compiled right inside `t.TempDir()`:

```go
srcFile := filepath.Join(t.TempDir(), "sleeper.go")
const sleeperSrc = "package main\nimport \"time\"\nfunc main() { time.Sleep(30 * time.Second) }\n"
_ = os.WriteFile(srcFile, []byte(sleeperSrc), 0o600)
exec.Command("go", "build", "-o", dstBin, srcFile).CombinedOutput()
```

Right alongside that came a classic `tmpfs` reminder: when a libvirt VM XML points at Cloud-Init `user-data` and `meta-data` files under `/run/libvirt/qemu/<vm>/`, everything works happily until the host reboots, `/run` evaporates, and `virsh start` fails with `unable to stat`. Persistent VM seed files belong under `/var/lib/`—or get regenerated right before boot.

---

## 2. Myelin: A Pure-Go Provisioner That Knows When `kexec` Isn't Enough

After cleanly splitting the pure-Go dataplane + UKI repo ([`axonwall/axonwall`](https://github.com/axonwall/axonwall)) from the full appliance/server/vault OS ([`Eluvixos/eluvixos`](https://github.com/Eluvixos/eluvixos)), both now share a new pure-Go (`CGO_ENABLED=0`) bare-metal provisioner and Day-2 lifecycle engine: [`axonwall/myelin`](https://github.com/axonwall/myelin).

My favorite piece is **`ClassifyTransition(state, upd)`**, which deterministically chooses the lightest safe transition instead of blindly calling `reboot`:

- **`live-reload`:** Config-only updates—no kernel switch at all.
- **`kexec`:** Standard kernel/OS updates—skips BIOS POST.
- **`warm-boot`:** Bootloader, partition, early microcode/IOMMU, SR-IOV changes, or hitting `MaxConsecutiveKexec`.
- **`cold-boot`:** Staged system firmware capsules, a wedged PCIe bus, or memory-encryption / TPM latch changes.

Underneath, Myelin's `StorageGraph` partitioner supports snapshot-first `64 GiB` root + `swap` + remainder `ZFS tank`, Btrfs-Snapper, ZFS-ZBM, `mdadm` RAID-1, and LUKS2/TPM2—plus an interactive partition editor TUI.

![Dark isometric cutaway illustration showing an intricate bronze multicall cam rejecting a mismatched key beside a single-purpose glowing cyan titanium module on the left, and four stacked smoked-glass optical launch tiers glowing emerald, cyan, amber, and violet above an NVMe array on the right](/img/2026-12-25-multicall-trap-and-myelin-boot-tiers.jpg)

![Side-by-side diagram contrasting the Rust uutils /bin/sleep multicall trap and /run tmpfs VM seed issue on the left with Myelin's four-tier ClassifyTransition boot state machine on the right](/img/2026-12-25-uutils-trap-and-myelin-classifier.svg)

---

## 3. NetMuxor v0.3.0: Hand-Rolled Split-DNS With a Generation-Counter Cache

In [`NetMuxor/NetMuxor#3`](https://github.com/NetMuxor/NetMuxor/pull/3), NetMuxor grew from a per-app proxy into split-DNS infrastructure listening on `127.0.0.1:1053` (UDP + TCP), alongside SOCKS5 `UDP ASSOCIATE`—with **zero new dependencies**:

- **Exact discovered peers:** Answers `A`/`AAAA` (`TTL 60`) directly from known peer IPs, working even where MagicDNS is turned off.
- **Suffix matches:** Forwards through the owning tailnet to `100.100.100.100:53` with health-aware failover. If every candidate is down, it returns `SERVFAIL` rather than hanging or leaking queries to public DNS.
- **Byte-for-byte fidelity + smart invalidation:** Preserves name compression, EDNS0 `OPT`, and `TC`-bit TCP refetch. Cached answers honor TTL (`5–300s`) and flush via a **router generation counter** on reloads, discovery changes, or health transitions—never thrashing on the routine 10-second refresh poll.

---

## 4. Kernel-Enforced ZFS WORM Holds and Why Exit Code `0` Lies

### Immutable Backups With `zfs hold`
Vault Edition in [`Eluvixos/eluvixos`](https://github.com/Eluvixos/eluvixos) now embeds Proxmox Backup Server (`:8007`) alongside S3 storage (`:8333`) and backs both with a daily `axonwall-vault-zfs-hold` timer. It snapshots recursively and attaches a kernel-enforced hold so even a stray `zfs destroy` bounces off for 30 days:

```sh
_today_snap="${ZFS_POOL}@vault-worm-${_snap_date}"
if ! zfs list -H -t snapshot "$_today_snap" >/dev/null 2>&1; then
    zfs snapshot -r "$_today_snap" || return 1
fi
zfs hold -r "$HOLD_TAG" "$_today_snap" 2>/dev/null || true
```

Only after a snapshot ages past `RETENTION_DAYS` does the script call `zfs release -r` and prune it.

### Treating `git diff` as the Source of Truth
Over in [`Eluvixos/router#89`](https://github.com/Eluvixos/router/pull/89) (open, not yet merged — its live gateway checks haven't run), wiring up the `cai` batch coding-agent harness surfaced a subtle automation trap: **a dead-gateway retry can still exit `0` with zero edits**. So the harness snapshots `git status` and `git diff` before and after every run, separates pre-existing dirty files, strips ambient `OPENAI_*` env vars, refuses `--yolo`, and measures real token usage from `request_logs` instead of guessing from character counts. (Meanwhile, [`axonwall/axonwall#352`](https://github.com/axonwall/axonwall/pull/352) closed a neat audit gap by masking pending fleet pairing codes as `•••-•••` everywhere after initial creation.)

![Dark macro editorial illustration showing an obsidian optical prism splitting incoming light into emerald, cyan, and amber armored fiber trunks on the left, beside a neat stack of glowing emerald glass snapshot plates locked inside a dark-titanium vault by golden retention clamps on the right](/img/2026-12-25-split-dns-prism-and-zfs-worm-vault.jpg)

![Diagram showing NetMuxor v0.3.0 split-DNS routing across exact peers, MagicDNS suffix forwarding, and generation-counter caching on top, above EluvixOS Vault ZFS WORM holds and Eluvix Router's diff-first cai harness card below](/img/2026-12-25-netmuxor-splitdns-and-zfs-worm.svg)

---

## Quick Recap

| Story | What Went Wrong / Challenge | The Fix |
| :--- | :--- | :--- |
| **uutils & `/run` traps** | Renamed `/bin/sleep` broke on Rust `uutils`; `/run` wiped on reboot | Compile 3-line Go sleeper; keep VM seeds off `tmpfs` |
| **Myelin boot tiers** | Blind `reboot` is either too disruptive or skips needed resets | `ClassifyTransition`: `live-reload` → `kexec` → `warm` → `cold` |
| **NetMuxor v0.3.0 DNS** | Multi-tailnet apps needed split-DNS without leaks or cache thrash | Hand-rolled `127.0.0.1:1053` mux + gen-counter TTL cache |
| **ZFS WORM & `cai`** | Backups need immutability; dead-gateway retries still exit `0` | `zfs hold -r eluvixos_worm` (30d); verify runs via `git diff` |

## Three Rules to Keep

- **Don't alias system binaries in tests.** Multicall tools like Rust `uutils` (or BusyBox) care deeply about `argv[0]`.
- **Match reboot weight to what actually changed.** Most updates only need `kexec`, while TPM latches and firmware capsules demand a cold power cycle.
- **Trust artifacts over exit codes.** A `git diff` proves a coding run did work, and a kernel `zfs hold` protects backups better than a polite retention policy.
