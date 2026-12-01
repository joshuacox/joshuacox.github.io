---
title: "Ring-0 eBPF Barriers, A 13x NetFlow Flood Fix, 74 Audit Seams, and Hermetic CI"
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
  - go
  - devops
photo_url: /img/2026-12-01-ring0-barriers-flood-gates-banner.jpg
description: "A 24-hour systems-engineering dispatch: outsmarting LLVM optimizer traps in Ring-0 eBPF with barrier_var() and ELF bytecode audits, bridging TC ingress skb->sk == NULL via a 4-tuple LRU map and race-free Go ring-buffer drains, cutting NetFlow template-flood decode cost 13x by hoisting one hot map allocation, an open PR tackling five silent fail-open seams from a 74-finding security audit, hardening immutable backup vaults, making non-root CI tests hermetically clusterless, fixing a Windows shell-guard regression, and drafting a Tekromancy deep dive on atomic boot environments."
---

Every systems engineer eventually learns a humbling truth: **the compiler, the test harness, and the "helpful fallback" are all secretly conspiring to violate your invariants.**

LLVM tries to help you by deleting a bitmask the Linux eBPF verifier desperately needs. A Go helper tries to help you by declaring a neat little 38-entry lookup map right inside a hot decode loop. An appliance installer tries to help you by falling back to a plaintext password when `scrypt` isn't found. And a CI runner tries to help you by keeping a preinstalled `kubectl` binary sitting in `$PATH` right where your "no cluster exists" unit test can trip over it.

Over the past 24 hours, eight engineering threads converged on one crisp discipline: **audit the compiled bytecode, hoist the hot allocation, and never fall back to plaintext or ambient trust.** Along the way an open pull request took on five silent fail-open seams from a 74-finding security audit, and the day closed with Axonwall 0.16.5.

Here is the full 24-hour systems-engineering pulse before we pop the hood on each track:

![24-Hour Systems Engineering Pulse covering Ring-0 eBPF Verifier Barriers, TC Egress-to-Ingress Cgroup Bridges, 13x NetFlow Template-Flood Speedup, 74 Security Audit Fixes, Fail-Closed Immutable Vaults, and Hermetic Non-Root CI](/img/2026-12-01-systems-pulse-radar.svg)

---

## 1. Ring-0 eBPF Verifier Engineering: Winning the Tug-of-War with LLVM

Writing eBPF in C is a bizarre three-way negotiation between **you**, **Clang/LLVM**, and the **Linux kernel verifier**. You write C that looks completely safe; LLVM runs aggressive optimizations that are 100% legal under the C abstract machine; and then the kernel verifier slams the door in your face with `R4 unbounded min/max value`—or worse, accepts the code on `x86_64` and rejects it on `arm64`.

Three subtle LLVM-vs-verifier fights—and one classic packet-parsing evasion—got permanently nailed down (commit `7ca8c673`, landed Nov 30):

### Defeating 32-Bit Sub-Register Splitting & Dead-Mask Elimination
When you clamp a variable-length read before calling `bpf_skb_load_bytes()` or `bpf_probe_read_user()`, LLVM often realizes *"hey, you already checked `len < 32`, so this `len & 0x1F` is redundant!"* and quietly erases the mask—or splits a 64-bit register into a 32-bit sub-register (`w4` vs `r4`) whose upper bounds the verifier can no longer prove.

The durable cure combines **`-mcpu=v3`** with a compiler optimization barrier (`barrier_var`) and **double-masking**:

```c
#ifndef barrier_var
#define barrier_var(var) asm volatile("" : "+r"(var))
#endif

/* Double-masking defeats LLVM dead-mask elimination so the kernel
 * verifier sees an unambiguous power-of-two immediate AND right
 * before bpf_skb_load_bytes(). */
__u32 bounded = load_len & 0x1F;
barrier_var(bounded);
bounded &= 0x1F;
if (bounded == 0)
    return;
if (bpf_skb_load_bytes(skb, opt_off, optbuf, bounded) != 0)
    return;
```

The exact same `barrier_var()` discipline applies to **BPF-LSM hooks**: returning a raw `int` can confuse older verifiers about signed 64-bit return ranges, so every denial return passes through a 64-bit `long` clamp bounded strictly to `[-4095, 0]`:

```c
static __always_inline long clamp_lsm_ret(int ret) {
    long r = (long)ret;
    barrier_var(r);
    if (r > -1)
        return -EPERM;
    barrier_var(r);
    if (r < -4095)
        return -EPERM;
    return r;
}
```

### Pre-Reassembly IPv4 Fragment Gating
At the Linux Traffic Control (TC) layer, you inspect packets **before** IP reassembly. If an attacker sends a trailing IPv4 fragment (`fragment offset != 0`), the bytes immediately following the IPv4 header are **arbitrary L4 payload**, not a TCP or UDP header! Naively parsing `tcph->dest` on trailing fragments lets attackers spoof ports or trigger false dark-port alerts.

One line closes the loophole cleanly:

```c
/* Count L3 bytes for trailing fragments, but NEVER parse fake L4 headers */
__u8 is_noninitial_frag4 = (iph.frag_off & bpf_htons(0x1FFF)) != 0 ? 1 : 0;
```

### Don't Trust Source Comments—Audit the Compiled ELF Bytecode in CI
Because a future Clang upgrade can change register allocation overnight, source-level discipline isn't enough. Unit tests now load the compiled `x86_64` and `arm64` `.o` ELF objects directly using `ebpf.LoadCollectionSpec`, locate every call to `FnSkbLoadBytes` and `FnProbeReadUser`, walk backward up to **16 BPF instructions** tracking register moves, and **fail CI** if any variable-length call lacks an explicit immediate `AND` mask in `{0x7, 0x1f, 0xff}`—backed by pure-Go `BPF_PROG_TEST_RUN` packet fixtures!

![Isometric technical illustration of the LLVM optimizer versus the Linux kernel eBPF verifier with crystalline register pipelines, barrier gates, 4-tuple correlation light bridges, and clean userspace ring-buffer drains](/img/2026-12-01-ebpf-verifier-compiler-duel.jpg)

---

## 2. Bridging TC Ingress `skb->sk == NULL` & Race-Free Go eBPF Lifecycles

Two classic eBPF engineering headaches live right at the boundary between kernel hooks and Go userspace managers:

### Solving the TC Ingress Socket-Attribution Blind Spot
When an application sends a packet, your **TC egress** hook has gold-plated context: `skb->sk` is populated, so you can grab both the container's `cgroup_id` and its `bpf_get_socket_cookie(skb)`.

When the reply arrives on **TC ingress**, however, the packet hasn't hit early demux yet—so **`skb->sk` is `NULL`**. Suddenly, half of every bidirectional conversation looks anonymous.

Instead of pulling in heavy conntrack machinery, a tiny **32,768-entry `BPF_MAP_TYPE_LRU_HASH`** bridges the two directions with bounded `O(1)` memory:
1. On **TC egress**, write `(src_ip, dst_ip, src_port, dst_port) → { cgroup_id, socket_cookie }`.
2. On **TC ingress**, reverse the 4-tuple and look up the owning `cgroup_id` and `socket_cookie`.
3. Because it's an `LRU_HASH`, idle flows evict themselves automatically—zero userspace garbage-collection timers required.

### Detaching Ring Buffers Without Deadlocking (or Use-After-Free)
In Go eBPF daemons, the nastiest crash happens during config reloads or shutdown:
- Goroutine A holds `m.mu` and calls `ringReader.Close()` + `objs.Close()`.
- Goroutine B (the ring-buffer consumer) wakes up from `ringReader.Read()`, tries to acquire `m.mu` to publish a parsed event, and **deadlocks**—or worse, another goroutine reads a BPF map right as `objs.Close()` frees its file descriptor.

The lock-safe pattern splits configuration state (`m.mu`) from BPF object ownership (`m.objsMu sync.RWMutex`) and **moves all blocking teardown outside `m.mu`**:

1. Under `m.mu`, atomically swap the live `links`, `ringReader`, and `ringDone` channel into a local `bpfHandles` struct, then **`m.mu.Unlock()`**.
2. Outside `m.mu`, close the TC/LSM links first (stopping new kernel events), close `ringReader`, and wait on `<-handles.ringDone` so the consumer goroutine exits cleanly without ever contending on `m.mu`.
3. Acquire `m.objsMu.Lock()`, call `objs.Close()`, and release—while concurrent map readers hold `m.objsMu.RLock()`.

Add `go test -race` with hammers toggling `Start()`, `ApplyConfig()`, and `Stop()` concurrently—plus `GOARCH=arm64` cross-compile checks in CI—and lifecycle races disappear for good.

![Architecture diagram of Ring-0 eBPF Verifier Hardening with barrier_var double-masking and IPv4 fragment gating on the left, and TC Egress-to-Ingress 4-Tuple LRU Correlation plus lock-safe Go ring-buffer drain on the right](/img/2026-12-01-ebpf-verifier-and-cgroup-bridge.svg)

---

## 3. How One Map Allocation Let a NetFlow Template Flood Starve Legitimate Flows

Here is a performance bug so clean it deserves a frame on the wall.

Imagine you've just built per-exporter fair queuing in your UDP NetFlow/IPFIX collector—backed by Deficit Round-Robin (DRR) backpressure, XDP admission, and `SO_REUSEPORT` eBPF steering—so one noisy router blasting a **5,000-definition NetFlow v9 template flood** can never starve legitimate flow telemetry from other routers.

Then you run a sustained end-to-end flood test… and legitimate throughput still craters! Why?

**Two separate gremlins were hiding in plain sight:**

### Gremlin #1: The 38-Entry Map Rebuilt 5,000 Times Per Packet
Deep inside the NetFlow template decoder sat a harmless-looking helper `ieName(entID, fieldType)` that mapped standard Information Element IDs (`1 → "octetDeltaCount"`, `8 → "sourceIPv4Address"`, etc.):

```go
// BEFORE: allocates and populates a 38-entry hash map on EVERY template field!
func ieName(entID uint32, ft uint16) string {
    names := map[uint16]string{
        1: "octetDeltaCount",
        // ... 37 more entries ...
    }
    if n, ok := names[ft]; ok {
        return n
    }
    return fmt.Sprintf("ie_%d", ft)
}
```

For normal 20-field templates, nobody noticed. For a single adversarial **5,000-field template-flood datagram**, `ieName` allocated 5,000 hash maps in a row, costing **~20 ms of pure CPU time per datagram**! Even with fair queuing between exporters, each time a worker picked up *one* flood packet, it stalled for 20 milliseconds—letting the attacker burn half of total decode capacity.

Hoisting `ieNames` into a package-level read-only `var` (concurrent-read safe after init) slashed flood decode cost from **~20 ms → ~1.5 ms**—a **13× speedup** from moving 40 lines out of a function body!

### Gremlin #2: The Loopback Test Harness That Defeated Its Own Fairness Queue
Even after the 13× speedup, a sustained-flood run *still* shed **84% of legitimate packets** (`16%` ingested). Why? Because both the flood generator and the legitimate exporter bound to **`127.0.0.1`**!

The collector's fair-queue keys buckets by exporter source IP—so putting attacker and victim on `127.0.0.1` dumped both streams into the exact same 128-slot ring buffer, where the flood immediately evicted legitimate packets before the fair scheduler even woke up. Separating the simulated exporters onto distinct source IPs jumped legitimate survival straight from **16% → 100%**.

> **Systems rule of thumb:** Per-source fair queuing isolates *queue space*, not *per-packet CPU*. And a fairness test that puts attacker and victim on the same loopback IP is only testing tail-drop!

One calibration note on the merged fix (PR #239, merge `8c855c24`): the final test dials the flood back from 5,000 to 500 template definitions per packet — still ~50× a realistic template count, with the 50% survival threshold unchanged — while the 20 ms decode cost and the 16% survival figure above come from the original 5,000-definition diagnosis. The new regression test `TestR5C_S1_SustainedFloodDistinctIPs` runs the sustained flood in-process (no UDP, so it works in the sandbox) and asserts legitimate traffic stays at or above 50% of offered load *and* that shedding actually happened, so the test proves something rather than passing vacuously.

![Dual-panel chart showing the 13x NetFlow template-flood decode speedup and 16% to 100% legit flow survival on the left, alongside five proposed fail-closed control-plane security audit fixes on the right](/img/2026-12-01-netflow-decode-and-audit-hardening.svg)

---

## 4. Anatomy of a 74-Finding Security Audit: Five Silent Fail-Open Seams

> **Status check:** these five fixes are *proposed*, not merged. RosieVilla opened PR #238 on Nov 30 addressing all 74 findings from a read-only audit (3 Critical, 18 High, 27 Medium, 26 Low); 66 of the findings are filed as issues #171–#236. The PR is still open and explicitly unverified — no build or test run happened before opening — so what follows is the audit's diagnosis plus the PR's proposed fix for each seam, awaiting verification before anything lands.

Running a deep, full-stack security audit across edge bootloaders, fleet controllers, GitOps pipelines, and management consoles surfaces a recurring villain: **features that quietly fail open for convenience**.

Five findings from a 74-item remediation sweep are universal enough that *every* infrastructure team should grep their own codebase for them today:

### 1. Unauthenticated Plaintext IMDS Auto-Probing (`169.254.169.254`)
If an edge appliance sees an empty controller URL and empty provisioning token at PID 1 boot and says *"let me check `169.254.169.254` just in case I'm in a cloud!"*, any rogue host on a bare-metal LAN can answer that link-local request and **plant an attacker-controlled hub URL, enrollment token, and CA certificate** on fresh boot.
- **Proposed fix:** Make IMDS **strictly opt-in** (`IMDSEnabled && !IMDSDisabled`), refuse credentials from plaintext IMDS, validate hub URLs as **`wss://`-only** (blocking `ws://` token leakage), and support optional **DHCP server IP pinning** so rogue DHCP offers are dropped at the door.

### 2. One Shared Token Wearing Two Hats
When a Zero-Touch Provisioning (ZTP) token serves as *both* a satellite-enrollment credential *and* a fleet-admin bearer token, compromising one field-deployed box hands the attacker the keys to the entire fleet.
- **Proposed fix:** Split enrollment tokens (single-purpose, least-privilege registration) cleanly from administrative credentials.

### 3. The 8-Hour Ghost Session (Revocation Key-Namespace Mismatch)
Here is a gloriously sneaky auth bug:
- On login, the session token stores a per-user revocation epoch under a **source-prefixed key** (`ldap:alice` or `oidc:alice`).
- When an admin deletes `alice` from a generic `removeUser("alice")` handler that doesn't pass the auth source, `bumpUserSessionEpoch("alice")` increments the bare key `"alice"`—leaving `ldap:alice` untouched!
- Result: **a deleted LDAP user's active console session survives for up to 8 hours** until JWT expiry.

```ts
// When the caller doesn't know the auth source, sweep EVERY namespace
// the user could possibly hold a live session under.
const keys =
  source === undefined
    ? [
        normalizeEpochUserKey(username),
        normalizeEpochUserKey(username, 'ldap'),
        normalizeEpochUserKey(username, 'oidc'),
      ].filter(Boolean)
    : [normalizeEpochUserKey(username, source)].filter(Boolean);
```

### 4. Unredacted GitOps State Commits
Automatic GitOps state tracking is awesome for rollback—right up until you realize it has been committing your entire unredacted `DesiredState` (passwords, API keys, private keys) into local git history forever.
- **Proposed fix:** `structuredClone(state)` and run `redactSecretsRecursively()` *before* serializing any YAML or JSON—and if the redactor module ever fails to import, **refuse to commit** rather than leaking raw secrets into `.git/`.

### 5. Atomic Canonical Configs & Symlink-Proof Mirror Adoption
When a controller maintains a canonical config file plus backup mirrors, two traps await:
1. If the canonical file exists but is corrupt, falling back to an older mirror enables a **revocation rollback attack** (resurrecting revoked keys!). Always fail closed on a corrupt canonical file.
2. If the canonical file is missing, never blindly adopt a mirror without checking `lstat()` first (rejecting symlinks, FIFOs, devices, and files not owned by the controller UID) and requiring an explicit operator confirmation hook!

```ts
function assertConfigFileSafe(filePath: string, label: string): fs.Stats {
  const st = fs.lstatSync(filePath);
  if (st.isSymbolicLink()) throw new Error(`Refusing symlinked ${label}: ${filePath}`);
  if (!st.isFile())        throw new Error(`Refusing non-regular ${label}: ${filePath}`);
  if (typeof process.getuid === 'function' && st.uid !== process.getuid()) {
    throw new Error(`Refusing ${label}: not owned by controller UID`);
  }
  return st;
}
```

![Isometric cutaway illustration of a fail-closed immutable server vault and zero-touch security fortress blocking crimson network probes while sealing atomic config vaults and a glowing loopback-bound emerald core](/img/2026-12-01-fail-closed-appliance-vault.jpg)

---

## 5. Immutable Vault Appliances: Zero-Fallback Packaging & PKI Hygiene

Building minimal Debian and Alpine appliance ISOs for immutable S3 Object-Lock backups puts every shell script under a microscope. Vault Phase 4 landed as PR #237 (merge `0e4a93ce`), with the Alpine secrets-tree fix following as PR #240 (merge `a278d47c`). Three crisp fail-closed fixes stood out:

1. **Refuse Plaintext Password Storage When `scrypt` Fails:** An installer tried hashing the initial admin password with Node, then Python3—and if both produced an empty hash, fell back to writing the raw `$ADMIN_PASSWORD` into `admin.env`. Because the console supported legacy plaintext comparison, a broken runtime silently persisted a recoverable root-equivalent password on disk! The fix is brutal and honest: if `$SCRYPT_HASH` is empty, log an error and **`exit 1`**.
2. **Never Mint a Self-Signed Leaf When a CA Exists:** During firstboot TLS setup, if the leaf cert/key is missing *and* `ca.crt` is already present, falling back to `openssl req -x509` mints a self-signed certificate that **does not chain to the CA**, silently breaking downstream S3 clients. Only allow self-signed fallback when no CA exists at all; otherwise abort loudly.
3. **Loopback-Bound Admin Planes & Flavor-Aware Build Scripts:** Bind internal storage admin/master ports strictly to `127.0.0.1` on minimal OpenRC images. And when a stripped-down vault flavor deliberately removes unused trees (like LDAP or HA PKI directories) earlier in the ISO build, guard downstream `chmod 0750` hardening loops with `if [[ -d "${dir}" ]]`—otherwise a security hardening line breaks the exact flavor that reduced the attack surface!

The day closed with **Axonwall 0.16.5** (main `7f2d85e5`, with release notes alongside), rolling the vault hardening, the NetFlow flood fix, and the eBPF verifier work into one release.

---

## 6. Hermetic CI on Non-Root Runners: Killing Ambient `$PATH` Leaks

Finally, three tiny Go test fixes delivered outsized CI reliability on unprivileged Linux runners (test-only fixes in PR #237, commit `a29cee99`, plus the ingest-worker wiring in PR #239):

| CI Failure Mode | Root Cause | Clean Hermetic Fix |
| :--- | :--- | :--- |
| **"No cluster" test fails with `connection refused :8080`** | GitHub runner happened to have `kubectl` preinstalled on `$PATH`, so `DisablePlugin` shelled out to it. | `t.Setenv("PATH", t.TempDir())` — scopes an empty `$PATH` to that test and auto-restores on exit! |
| **Workstation provisioning test fails on `/etc`** | Test verifies fail-closed provisioning into `/etc/*`, which requires root privileges. | Explicit `if os.Geteuid() != 0 { t.Skip(...) }` instead of ambiguous permission errors. |
| **UDP e2e flood harness reports `0 flows/sec`** | Test called `serveUDP()` without `startIngestWorkers()`, leaving datagrams parked in an undrained queue. | Start the exact production worker pool and `defer rt.closeIngest()` cleanly. |

That `t.Setenv("PATH", t.TempDir())` one-liner is pure magic—any time your Go test asserts "behavior when external binary X is absent," pointing `PATH` at a fresh empty `t.TempDir()` guarantees your laptop and your CI runner behave identically.

---

## 7. CrewsAIdarr on Windows: The One-Line Fix That Broke Every Shell Command

Windows CI caught a regression hiding inside the previous day's Windows-awareness work — and it's a perfect example of an API that looks like a string operation but is secretly a tiny template language.

Python's `re.sub()` parses its replacement argument as a *template*: backslash sequences in the replacement get interpreted, not passed through. So when the shell guard substituted a Windows home directory (`C:\Users\...`) into a command and `HOME` was absent, `re.sub` choked on the `\U` escape and raised `re.PatternError: bad escape \U` — on **every shell command**, breaking the shell guard itself and the linear-mode confirmation test on the Windows 3.13 CI leg.

The fix (`04695990d`) is a one-word change in spirit: pass the home directory to `re.sub` via a **callable** instead of a string, so it's inserted literally and never template-parsed. The same commit adds a regression test that reproduces the `PatternError` by simulating a backslash home directory with `HOME` removed, plus a drive-agnostic fix to the subagent-root test (on multi-drive runners the resolver anchors `/etc` to a different drive than `os.path.abspath` assumes). CI on the fix went green across the board — builds 3.11 through 3.14, pre-commit, and Docker. The PR #7 merge itself landed just after this post's cutoff, so it leads tomorrow's devlog.

---

## 8. Meanwhile, on Tekromancy: Atomic Boot Environments Without GRUB2

A new deep-dive draft landed at 08:09 CST, just inside this post's window: **ZFSBootMenu, `kexec_file_load(2)`, and autonomous boot-watchdog rollback** — engineering atomic A/B Linux rootfs upgrades without GRUB2 or out-of-band IPMI. The pitch: GRUB2's clean-room ZFS parser lags years behind upstream OpenZFS, forcing fragile two-pool `bpool`/`rpool` splits where `/boot` kernels and `/lib/modules` drift out of sync across rollbacks; replacing it with a ZFSBootMenu unified kernel image, `kexec_file_load(2)`, isolated `canmount=noauto` boot environments, and `boot_id`-verified canary rollouts collapses the failure planes into a self-healing pipeline. Still `draft: true` — publishing is a separate step.

---

## Engineering Takeaways Cheat Sheet

| Domain | The Subtle Trap | The Durable Fix |
| :--- | :--- | :--- |
| **Ring-0 eBPF** | LLVM strips masks & splits 64-bit regs; trailing IPv4 fragments spoof L4 ports. | `-mcpu=v3` + `barrier_var()` double-masking + `(frag_off & 0x1FFF) == 0` + ELF bytecode tests on `x86_64`/`arm64`. |
| **TC & Go Lifecycles** | TC ingress has `skb->sk == NULL`; closing ringbuf under `m.mu` deadlocks or UAFs. | 32K `LRU_HASH` 4-tuple cgroup bridge + swap handles under `mu`, drain `ringDone` outside, close under `objsMu`. |
| **Telemetry Fairness** | Per-call map literal in `ieName()` turns 5K-field flood into 20ms CPU stall; shared loopback IP defeats DRR. | Hoist static `ieNames` map (13× faster → ~1.5ms) + test fairness with distinct exporter IPs. |
| **Control-Plane Audit** | Default IMDS probing, shared ZTP/admin tokens, bare-key LDAP revocation, raw GitOps commits, symlink mirrors. | Explicit IMDS opt-in + `wss://`, split creds, multi-prefix epoch sweep, fail-closed redaction, `lstat()` + confirmation hook — proposed in open PR #238, not yet merged. |
| **Windows Shell Guard** | `re.sub` parses the replacement as a template, so a `C:\Users\...` home dir raises `bad escape \U` on every command. | Pass the replacement via a callable; add a backslash-home regression test; CI green on 3.11–3.14. |
| **Immutable Vault ISOs** | Plaintext password fallback when `scrypt` fails; self-signed leaf over CA; unguarded `chmod` on stripped trees. | Abort install on empty hash, fail closed if `ca.crt` exists, bind admin to loopback, guard `[[ -d ]]` per flavor. |
| **Hermetic Go CI** | Ambient `kubectl` in runner `$PATH`; non-root `/etc` writes; undrained test queues. | `t.Setenv("PATH", t.TempDir())`, explicit `os.Geteuid()` skip, and full production worker wiring. |

---

## Closing Thought

Notice the common thread running from Ring-0 BPF instructions all the way up to shell installers and Go CI harnesses? **Convenience fallbacks and invisible ambient state are where reliability goes to die.**

The compiler assumes it can drop your mask. The bootloader assumes it can trust link-local IMDS. The installer assumes plaintext is better than aborting. The test runner assumes `$PATH` is empty.

Every time you replace an implicit assumption with an explicit barrier—a `barrier_var()`, an ELF bytecode assertion, a `t.Setenv("PATH", t.TempDir())`, or a loud `exit 1`—the whole system gets a little quieter, a little faster, and a lot harder to break.
