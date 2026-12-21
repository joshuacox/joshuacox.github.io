---
title: "When Even root Gets EACCES: Four Good Bugs and One Safe Secret Handoff"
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
  - go
photo_url: /img/2026-12-20-atomic-ioctl-age-handoff-veth-banner.jpg
description: "Four memorable Linux and systems engineering stories from the past 24 hours: clearing root-proof EACCES with FS_IOC_SETFLAGS, shipping RAM-only age (X25519) credential handoff, fixing a veth 'eth0' collision under net.ifnames=0, and catching PyAV 19 and LuaJIT 32-bit UUID bugs."
---

Every Linux engineer eventually hits the error that breaks your mental model of UID `0`: **`Permission denied` as `root`**.

That was the highlight of a day full of small, sharp systems bugs—alongside a much cleaner way to hand off passwords, a temp interface that picked a fight with `eth0`, and two sneaky runtime traps in Python and LuaJIT. Here are the five bits actually worth remembering.

![Overview of the four core stories: atomic FS_IOC_SETFLAGS renames, RAM-only age X25519 credential handoff, veth eth0 collisions with ordered bridge cutovers, and the PyAV 19 and LuaJIT UUID bugs](/img/2026-12-20-systems-engineering-pulse.svg)

---

## 1. When Even `root` Gets `EACCES`

During an upgrade of [`axonwall/axonwall`](https://github.com/axonwall/axonwall), the daemon tried to update `/var/lib/axonwall/slot_versions.json` with `os.WriteFile(...)`—and threw away the error with `_ =`.

On real hosts, that write failed with **`EACCES` even as `root`**. Because the error was swallowed, `slot_versions.json` quietly went stale, so the UI and downgrade checks kept insisting the *old* release was still installed.

The fix ([PR #338](https://github.com/axonwall/axonwall/pull/338)) turns that write into a safe, loud three-step replace:

1. **Stage in the same directory** with `os.CreateTemp`, set mode `0664`, and close the file.
2. **Swap atomically** with `os.Rename(tmpPath, path)` so read-only modes or foreign ownership on the old file don't block the update.
3. **If `os.Rename` is still denied**, clear Linux's `FS_IMMUTABLE_FL` (`0x10`) and `FS_APPEND_FL` (`0x20`) inode flags via `ioctl`, retry once, and **log the failure loudly** if it still breaks.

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
		return nil // filesystem doesn't support inode flags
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

> **The real lesson:** Never write `_ =` in front of a file that tells the rest of your system what version it is running.

---

## 2. Password Resets That Never Touch Disk

Handing a fresh password or WireGuard config to a teammate shouldn't involve pasting plaintext into chat. [PR #336](https://github.com/axonwall/axonwall/pull/336) added **zero-plaintext-on-disk credential handoff** using standard [`age`](https://age-encryption.org/) (X25519) encryption.

Three small design choices make it genuinely solid:

- **Public keys only.** Users store an `age1...` public key in a `0600` file. If someone accidentally pastes an `AGE-SECRET-KEY` private key, the API rejects it outright so secrets never sit on the server.
- **Plaintext stays in RAM.** Generated passwords and WireGuard configs (`axonwall.conf.age`) are encrypted strictly in memory into standard `age` v1 files that decrypt cleanly with `age` or `rage`. Even the issuing admin never sees the plaintext password.
- **Audit before you mutate.** The server records *who* reset *whom* and the recipient key fingerprint (never the secret) *before* changing the password. If encryption or auditing fails, the account is untouched; if setting the password fails, the ciphertext is thrown away.

![Dark isometric hardware cutaway of a faceted sapphire cryptographic vault glowing emerald in suspended upper memory traces above sealed flash slabs beside a titanium cylinder lock releasing an amber pin](/img/2026-12-20-age-x25519-ram-vault-and-ioctl.jpg)

![Side-by-side diagram showing atomic temp-rename plus FS_IOC_SETFLAGS recovery on the left and RAM-only age X25519 credential handoff on the right](/img/2026-12-20-atomic-ioctl-and-age-handoff.svg)

---

## 3. Never Name a Temp `veth` Interface `"eth0"`

When a firewall runs a live connectivity probe by spinning up an ephemeral network namespace and a `veth` pair, picking `"eth0"` for the peer interface feels harmless—right up until you run it on a box booted with `net.ifnames=0`.

Then your temporary probe interface collides straight into the real `eth0`.

The fix generates unique names (`axprobe-*`, `axpv*`, `axpp*`) per probe and cleans up all three on exit:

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

Right beside that fix, cutover applies now follow a strict **bridge-first sequence** (`Netdev → Virt → HA`): create `br-wan`/`br-lan` first, start the Hosted Edge VM second, and let Keepalived bind third. If a cutover rolls back, it also deletes any newly added edge bridges that weren't in the last-known-good config.

![Dark studio macro photograph of cyan, emerald, and violet fiber-optic conduits converging through a machined titanium multiplexer block over black heatsink fins alongside an isolated warm amber optical bridge](/img/2026-12-20-veth-netns-and-netmuxor-mesh.jpg)

---

## 4. Two Tiny Bugs That Punched Above Their Weight

Some bugs are huge architectural puzzles. Others are one line of code sneaking up behind you.

### Unpinned `PyAV 19` Broke `faster-whisper`
An unpinned `uv pip install` pulled **`av==19.1.0`**, which quietly removed the `metadata_errors` keyword argument that `faster-whisper==1.2.1` passes when opening audio files. Speech-to-text failed everywhere that virtualenv ran until we pinned `av<19`. If a Python library wraps C bindings like FFmpeg, always put an upper bound on the binding major version.

### LuaJIT's 32-Bit `math.random` Overflow
Inside an embedded LuaJIT terminal UI, generating firewall rule UUIDs with a wide `math.random` range overflowed 32-bit math and failed UUID schema checks. On top of that, raw `\r\n` newlines inside status messages broke single-line rendering. Splitting the randomness into two 24-bit hex draws and stripping newlines fixed both in three lines:

```lua
local msg = (App.status_msg or ""):gsub("[\r\n]+", " ")
local u = string.format("00000000-0000-4000-8000-%06x%06x",
  math.random(0, 0xffffff), math.random(0, 0xffffff))
```

![Diagram showing deterministic Netdev to Virt to HA cutover order and the veth eth0 collision fix on top, with PyAV 19.1 vs faster-whisper and the LuaJIT 32-bit UUID fix side by side below](/img/2026-12-20-cutover-veth-and-runtime-traps.svg)

---

## Quick Recap

| Story | What Went Wrong | The Fix |
| :--- | :--- | :--- |
| **`slot_versions.json`** | `root` hit `EACCES` on in-place write; `_ =` hid it | Atomic temp+rename, clear immutable/append flags via `ioctl`, log loudly |
| **`age` handoff** | Safe way needed to share resets and WireGuard configs | Public `age1...` keys only, encrypt in RAM, audit before mutating |
| **Probe `veth` + cutover** | Hardcoded `"eth0"` collided under `net.ifnames=0` | Unique `axprobe-*`/`axpv*`/`axpp*` names + `Netdev → Virt → HA` order |
| **`PyAV` & LuaJIT** | `av==19.1.0` broke Whisper; `math.random` overflowed | Pin `av<19`; split UUID randomness into two `%06x` draws |

## Three Rules to Keep

- **Check errors on state files.** If even `root` can't overwrite a file, look at `FS_IMMUTABLE_FL` and `FS_APPEND_FL`—and swap files via `rename`, not truncation.
- **Audit before you change a secret.** Reject private keys in public-key fields and keep plaintext strictly in memory.
- **Never assume a name or version is fixed.** Don't hardcode `"eth0"` inside temp namespaces, and pin major versions on C-binding wheels like `av`.
