---
title: "135 Security Fixes in One Day: Fail-Closed Routers, HA Standby Fencing, Debian live-build Snapshots, Klipper :443 Hijacks, and Self-Healing DataStore"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - security
  - linux
  - kubernetes
  - networking
  - android
  - typescript
photo_url: /img/2026-12-15-security-hardening-ha-fencing-banner.jpg
description: "A 24-hour systems-engineering dispatch: merging 135 security audit fixes across Eluvix (PR #65, 74 findings) and Axonwall (PR #303, 61 findings) plus quorum write fencing, HA standby read-only guards, Debian live-build config/apt/apt.conf snapshot rules, and Node 22 IPC test isolation across v0.21.1-v0.22.11; untangling K3s Klipper ServiceLB :443 nftables DNAT hijacks and etcd/raft zombie VIPs; fixing a CI-only Glyphrig v0.6.1 HTML test leak by scoping assertions to <main>; and turning Android Jetpack DataStore CorruptionException crash loops into self-healing recovery."
---

Every security audit has a signature failure mode: not the exotic zero-day, but the quiet **assumption** you wrote three months ago that suddenly collides with CI runners, standby cluster nodes, or truncated flash storage.

Over the past 24 hours, **135 audit findings** landed across an AI gateway router and a declarative Linux firewall, kicking off a chain reaction of subtle real-world edge cases: an environment-variable denylist that blocked legitimate HMAC secrets, a `live-build` snapshot rule ignored by `apt-get` inside `lb installer`, a Node 22 `node:test` IPC deserialization flake, a K3s `nftables` DNAT rule hijacking TLS port `443` away from a host reverse proxy, a CI-only JSON drawer leaking strings across HTML pages, and a malformed Protobuf preferences file trapping an Android app in an infinite boot crash loop.

![24-Hour Systems Engineering Dispatch for Dec 14 to Dec 15, 2026 summarizing 135 security fixes across Eluvix and Axonwall, HA standby fencing, Klipper port 443 DNAT fixes, Glyphrig v0.6.1, and Jetpack DataStore recovery](/img/2026-12-15-systems-engineering-pulse.svg)

---

## 1. Remediating 74 Findings Without Breaking Federation (`Eluvixrouter/eluvix`)

Merging **[PR #65](https://github.com/Eluvixrouter/eluvix/pull/65)** (`+3979 / -1043` across `110` files) addressed **74 security audit findings** in a single coordinated push across router-core, zero-trust agent policy (ZTAgent/OPA), remote peer federation, and web/desktop surfaces—plus dependency alignment in [PR #66](https://github.com/Eluvixrouter/eluvix/pull/66).

Hardening at that scale immediately stress-tests every boundary where "safe default" and "legitimate operator workflow" touch. Four surgical follow-up fixes inside the PR tell the story best:

1. **Narrowing `ENV_SECRET_DENY` in [`secrets.ts`](https://github.com/Eluvixrouter/eluvix/blob/main/packages/router-core/src/secrets.ts):**
   The first hardening pass blocked `ELUVIX_.*` and `PAPERCLIP_.*_SECRET` across `env:` SecretRef lookups to keep the router's own credentials out of upstream payloads. In end-to-end integration tests, that broad pattern accidentally broke operators naming their own HMAC secrets under that prefix (such as `env:PAPERCLIP_ELUVIX_HMAC_SECRET`). Tightening the denylist specifically to `ELUVIX_ADMIN.*` and `.*_ADMIN_PASSWORD` (alongside cloud/vault prefixes like `AWS_*`, `GCP_*`, `AZURE_*`, `VAULT_*`) protects router internals without starving legitimate HMAC signing workflows.

   ```ts
   // Narrowed env SecretRef denylist: blocks router/cloud credentials
   // while allowing operator-configured upstream/HMAC secrets.
   const ENV_SECRET_DENY =
     /^(ADMIN_PASSWORD|LEGACY_ADMIN_PASSWORD|NEXTAUTH_SECRET|AWS_.*|GOOGLE_APPLICATION_CREDENTIALS|GCP_.*|AZURE_.*|BAO_.*|VAULT_.*|ELUVIX_ADMIN.*|.*_ADMIN_PASSWORD)$/;
   ```

2. **Sanitized Peer-Upstream Telemetry & Bounded Federation Hops (`2 -> 3`):**
   Auditing header forwarding (`L8`) strips raw `x-eluvix-*` headers from untrusted hops—yet trusted peer federation still needs visibility into which downstream backend served a routed call. The router now validates the peer header with `/^[A-Za-z0-9._-]{1,128}$/` and re-emits it cleanly as `x-eluvix-remote-upstream`. Meanwhile, fixing hop-counter accounting (`M2`) caused legitimate local-harness requests (`hops=1`) forwarding once to a trusted remote GPU peer (`hops=2`) to hit the old `hops >= 2` cliff. Raising the fail-closed ceiling consistently across `router-core` and the desktop MCP guard to `hops >= 3` lets one harness + one federation hop succeed while slamming the door on deeper recursion.
3. **Self-Interpreter Trust on CI Runners (`cli-exec.ts`):**
   Blocking execution of group- or world-writable CLI executables is essential security hygiene—until a CI runner's shared Node toolcache lives in a directory owned by another UID with group write bits set, and the router spawns `process.execPath` as a subprocess interpreter. Checking `resolved === fs.realpathSync(process.execPath)` grants an explicit self-trust exemption (if the interpreter running the process right now could be swapped out, the game is already over) while rejecting every untrusted third-party binary.
4. **Honest TLS Pinning & SSRF Test Fixtures:**
   Follow-up commits `afa19bb` and `453b1ee` fixed an edge case where empty `tlsOptions` was misread as an active pin (self-signed LAN links now require explicit pinning), enforced opt-in config writes, dropped unattributed memory recall results (`S9`), and switched SSRF tests from flaky DNS names to IP-literal fixtures.

---

## 2. 61 Audit Fixes, Quorum Fencing, Standby Guards, and Debian `live-build` Snapshots (`axonwall/axonwall`)

While `Eluvix` closed 74 findings, **[`axonwall/axonwall`](https://github.com/axonwall/axonwall)** shipped a whirlwind sequence from **`v0.21.1` all the way to `v0.22.11`**:
- **[PR #303](https://github.com/axonwall/axonwall/pull/303):** `61` security audit fixes (`+2897 / -451`, `81` files)
- **[PR #301](https://github.com/axonwall/axonwall/pull/301):** Quorum write fencing behind `ha.fencing` (`F1-F10`, `+4107 / -30`) + lab proof kit in [PR #302](https://github.com/axonwall/axonwall/pull/302)
- **[PR #299](https://github.com/axonwall/axonwall/pull/299):** Consolidated follow-ups — plugin pin bump, README download links pointed at `releases/latest`, atomic NSS writes moved to unique `O_EXCL` temp files (a planted symlink could redirect the root daemon's write; shadow content is never briefly world-readable), and non-integrated `ca.mode` fenced to a single server so replicas always render integrated CA state

![Isometric dual hardware firewall modules showing an active emerald master connected over fiber and copper buses to an amber hexagonally fenced read-only HA standby replica](/img/2026-12-15-fail-closed-quorum-vault.jpg)

### Enforcing HA Standby Read-Only Semantics (`v0.22.11`)

In an active/passive firewall cluster, the quietest split-brain bug is human, not hardware: an operator logs into the secondary node's management console, creates a user or directory mapping, watches it succeed locally, and loses it on the next primary sync—or triggers conflicting VRRP state.

Commit `7897fd08` wired `assertHaMasterForWrite(section)` across identity and mesh write routes (`/api/system/users`, `/groups`, `/directory`, `/vpn/mesh`), backed by unit tests in `ha-guard.test.ts`, plus a UI read-only guard on the console itself and a single-node Edge VRRP notification fix in `axonwall-ha-notify`:

```ts
export async function assertHaMasterForWrite(section: string): Promise<void> {
  const status = await getHaWriteStatus();
  if (status.isStandby) {
    const guidance = status.masterHint
      ? ` Make this change on the HA Config Master (${status.masterHint}) or promote this node on /ha.`
      : ' Make this change on the HA Config Master or promote this node on /ha.';
    throw new Error(
      `HA Standby Read-Only: cannot modify ${section} on a non-master HA host.${guidance}`
    );
  }
}
```

### Installer Hardening & Interactive Controls (`v0.22.9`–`v0.22.11`)

Booting an interactive non-UKI appliance installer used to accept an empty admin password too easily. Across three iterative commits (`07121c8b`, `fa88c035`, `d763ec9c`), `axonwall-install` across both Alpine overlay and Debian `includes.chroot` targets now requires a non-empty admin password, prompts for the initial administrator username, supports fetching public SSH keys from GitHub during install, and offers a generated **64-character random password** for operator-free setups.

### Why `config/apt/99*.conf` Didn't Save `live-build` (`v0.22.6`–`v0.22.7`)

Reproducible OS image builds rely on pinned Debian historical snapshots—and historical snapshots eventually trip APT's `Valid-Until` freshness signature check. Dropping `Acquire::Check-Valid-Until "false";` into `config/apt/99snapshot-valid-until.conf` worked for early stages, yet ISO builds still failed during `lb installer`.

Digging into `live-build 1:20250814` revealed why: `installer_debian-installer` creates a fresh chroot from `cache/bootstrap` and executes a bare `apt-get update` **without** forwarding `$APT_OPTIONS`. Only `config/apt/apt.conf`—which `lb chroot_apt` explicitly copies to `chroot/etc/apt/apt.conf` before installation stages and strips during teardown—survives into every sub-stage:

```sh
# lb chroot_apt copies config/apt/apt.conf -> chroot/etc/apt/apt.conf
# across lb installer stages (where bare apt-get update ignores $APT_OPTIONS).
mkdir -p config/apt
printf 'Acquire::Check-Valid-Until "false";\n' > config/apt/apt.conf
```

Meanwhile, `v0.22.4`–`v0.22.5` eliminated a subtle **Node 22 `node:test` IPC deserialization flake** (`FileTest.#processRawBuffer` corruption under concurrent Turbo CI runs) simply by spawning each sorted `test/*.test.js` file sequentially inside its own `node` child process via `execFileSync`.

![Technical architecture diagram detailing Eluvix bounded federation hops (cap 3) and narrowed ENV_SECRET_DENY on the left, alongside Axonwall HA standby assertHaMasterForWrite fencing and live-build config/apt/apt.conf propagation on the right](/img/2026-12-15-ha-standby-fencing-and-router-guards.svg)

---

## 3. When Klipper ServiceLB Hijacks Port `:443` — Plus *Killing the Zombie VIP*

Debugging a mesh coordinator control plane when every external request lands on the *wrong* TLS certificate is a classic Linux packet-flow puzzle. Inbound client TLS connections aimed at a host-resident reverse proxy were reaching a cluster ingress pod instead—and `curl` against the mesh health endpoint stalled before TLS negotiation even reached the coordinator.

The culprit lived in `nftables` **`PREROUTING`**:

When an in-cluster ingress controller runs as **`type: LoadBalancer`** in K3s with the default **Klipper ServiceLB** controller enabled, Klipper schedules host-port `svclb-*` DaemonSet pods and injects host-level DNAT rules directly into `PREROUTING` for port `:443`. Packets destined for the host reverse proxy never reach the host userspace socket at all—the kernel transparently DNATs them into the cluster overlay!

Once the cluster ingress was moved onto a dedicated `NodePort` (removing the `:443` `LoadBalancer` claim), Klipper's `PREROUTING` trap disappeared cleanly, the host proxy terminated TLS again, and the mesh health probe snapped immediately to `HTTP/2 200 {"status":"pass"}`.

On the high-availability documentation front, a companion deep dive landed in [`Tekromancy/blog`](https://github.com/Tekromancy/blog) (*"Killing the Zombie VIP"*): dissecting K3s embedded `etcd/raft` `commitTo` panics, Keepalived `/readyz` VRRP weight-preemption arithmetic so an unhealthy control-plane node surrenders its floating VIP immediately rather than acting as a black-hole "zombie master", and safely preventing `--cluster-init` split-brain rewrites during single-node vs. multi-node recovery.

![Studio optical prism over dark heatsink fins steering cyan light beams around a crimson DNAT trap into an illuminated emerald storage cube surrounded by amber fragments](/img/2026-12-15-nftables-prism-datastore-healing.jpg)

---

## 4. Scoping CI HTML Assertions to `<main>` (`Glyphrig/Glyphrig v0.6.1`)

Sometimes a test fails **only** inside GitHub Actions while passing 100% locally, with zero randomness involved. After adding end-to-end compiled CLI binary and browser-extension manifest smoke tests (`3609e2c`), [`Glyphrig`](https://github.com/Glyphrig/Glyphrig) hit an assertion failure on a tag isolation check: a test verified that `ipmi.example` did *not* render inside a sibling tag's static page (`tags/dc1/opnsense/index.html`), yet `toContain()` found it anyway!

Inspection showed why CI differed from local development: when `GITHUB_REPOSITORY` is exported in the runner environment, `QuickAddDrawer` embeds `#glyphrig-quickadd-data` containing `existingIndex` (a JSON catalog of every bookmark URL in the repository) inside the shared page layout. The bookmark wasn't rendered in the tag grid at all—it was sitting in hidden navigation state!

Scoping the HTML test assertion specifically to the **`<main>`** element boundary (fix `d0a54178`) eliminated the false positive while keeping strict regression guarantees in **`v0.6.1`**:

```ts
const dc1OpnHtml = await fs.readFile(path.join(outDir, 'tags/dc1/opnsense/index.html'), 'utf8');
const dc1OpnMain = dc1OpnHtml.match(/<main[\s\S]*?<\/main>/)?.[0] ?? '';
expect(dc1OpnMain).toContain('https://opnsense.dc1.example.com');
expect(dc1OpnMain).not.toContain('https://ipmi.dc1.example.com');
```

---

## 5. Turning Android Jetpack DataStore `CorruptionException` Into Self-Healing Restarts

Few mobile bugs feel more infuriating to users than an app that crashes immediately on every launch—and keeps crashing even after rebooting—because a 200-byte binary preferences file was truncated mid-flush.

Inspecting crash tombstones and `logcat` on an Android test handset surfaced:

```text
androidx.datastore.core.CorruptionException: Unable to parse preferences proto.
```

Jetpack `preferencesDataStore` persists typed key-value state as a serialized Protobuf file (`*.preferences_pb`). Without an explicit recovery handler, any corrupted byte in that file throws `CorruptionException` straight into the first coroutine collecting `dataStore.data` on cold start, tearing down the process before the UI even renders.

The permanent fix takes two defensive layers across every repository and tracker reading `DataStore<Preferences>`:
1. Register a **`ReplaceFileCorruptionHandler`** at delegate construction time to wipe damaged bytes back to `emptyPreferences()`.
2. Guard the cold-stream collector with Kotlin Flow **`.catch`** for transient **`IOException`** reads so disk glitches fall back gracefully instead of crashing startup, while rethrowing cancellation or programmer errors:

```kotlin
val Context.appDataStore: DataStore<Preferences> by preferencesDataStore(
    name = "app_settings",
    corruptionHandler = ReplaceFileCorruptionHandler(
        produceNewData = { emptyPreferences() }
    )
)

class PreferencesRepository(private val context: Context) {
    val settingsFlow: Flow<AppSettings> = context.appDataStore.data
        .catch { exception ->
            if (exception is IOException) {
                emit(emptyPreferences())
            } else {
                throw exception
            }
        }
        .map { preferences -> mapSettings(preferences) }
}
```

![Diagram showing before and after flows for K3s Klipper port 443 PREROUTING DNAT interception versus clean NodePort host proxy routing on top, and Jetpack DataStore CorruptionException self-healing via ReplaceFileCorruptionHandler and Flow catch on the bottom](/img/2026-12-15-klipper-dnat-and-datastore-recovery.svg)

---

## Summary Scorecard Across Today's Stack

| System / Layer | Root Cause Exposed | Production Fix Landed | Key Verification Signal |
| :--- | :--- | :--- | :--- |
| **`Eluvixrouter/eluvix`** | 74 audit gaps + broad `ENV_SECRET_DENY` & hop-cap clash | Narrowed denylist, hops cap `2 -> 3`, self-interpreter trust, `x-eluvix-remote-upstream` | `PR #65` merged (`110` files, `+3979/-1043`) |
| **`axonwall/axonwall`** | Standby console mutations & `lb installer` ignoring `99*.conf` | `assertHaMasterForWrite()`, `config/apt/apt.conf`, Node 22 per-file test runner | `v0.22.11` shipped + `PR #301`/`#302`/`#303` merged |
| **K3s / `nftables` / `etcd`** | Klipper `LoadBalancer :443` DNAT stealing host TLS traffic | Shifted ingress to `NodePort` + `/readyz` VRRP preemption notes | Host proxy `:443` returns `HTTP/2 200 {"status":"pass"}` |
| **`Glyphrig/Glyphrig`** | `GITHUB_REPOSITORY` JSON catalog triggered false-positive substring match | Scoped tag isolation assertions to `<main>...</main>` + smoke tests | `v0.6.1` released Dec 14 |
| **Android DataStore** | Unhandled `CorruptionException` crashed cold boot on corrupt proto | `ReplaceFileCorruptionHandler` + `IOException` Flow `.catch` | Clean cold startup on safe defaults |

## Practical Engineering Takeaways

- **Denylists need operator escape hatches:** Match the exact router-owned prefixes (`ELUVIX_ADMIN*`) rather than reserving an entire shared ecosystem namespace.
- **Standby UIs must refuse writes at the server boundary:** A hidden button isn't HA fencing—`assertHaMasterForWrite()` belongs inside every API mutation handler and apply path.
- **Know which stage ignores `$APT_OPTIONS`:** In Debian `live-build`, only `config/apt/apt.conf` propagates cleanly into `chroot/etc/apt/apt.conf` across `lb installer`.
- **Inspect host `PREROUTING` before blaming TLS certificates:** On single-node or shared-host K3s nodes, Klipper ServiceLB intercepts port `:443` before user-space proxies ever accept a socket.
- **Never trust substring matching on full HTML documents—or bare DataStore streams:** Scope DOM tests to `<main>` and always pair `preferencesDataStore` with `ReplaceFileCorruptionHandler` plus `.catch { if (it is IOException) ... }`.
