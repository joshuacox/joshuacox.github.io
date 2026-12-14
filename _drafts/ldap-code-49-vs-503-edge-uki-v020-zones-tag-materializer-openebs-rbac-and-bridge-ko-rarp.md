---
title: "Only Code 49 Is a Bad Password: Honest 503s, Edge UKI v0.20, Glyphrig Zones, OpenEBS RBAC Mismatches, and 30-Second STP vs. RARP"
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
  - kubernetes
  - networking
  - ldap
  - go
photo_url: /img/2026-12-14-honest-503-edge-uki-zones-banner.jpg
description: "A 24-hour systems-engineering dispatch: fixing DeckNexus to treat only LDAP code 49 as invalid credentials while surfacing network/TLS failures as HTTP 503 and closing a same-millisecond session revocation race; shipping Axonwall v0.19.5 through v0.20.1 with WAN-dedicated Edge UKIs, pure-Go VRRP, DKIM-to-DNS mediation, SessionExpiryGuard, and declarative K3s LDAPS firewall rules; releasing Glyphrig v0.6.0 with a Zones tag materializer and local studio backend; debugging OpenEBS ZFS RBAC namespaces and NetBox ALLOWED_HOSTS probes; and dissecting Linux bridge.ko 0xfe TAP MACs and 30-second STP delays swallowing 1.25-second KVM RARP bursts."
---

There are few error messages in operations more misleading than a login portal cheerfully telling you **"Invalid username or password"** when the firewall just dropped TCP port `636` to your LDAP directory.

Yesterday's stack trace across identity portals, declarative firewall compilers, Kubernetes controllers, bookmark tree materializers, and Linux Ethernet bridges shared one crystal-clear rule: **never mask an infrastructure fault behind an application-level denial, and never leave a live firewall hotfix outside declarative state.**

![24-Hour Systems Engineering Pulse for Dec 13 to Dec 14, 2026 covering DeckNexus honest 503 auth signaling and session revocation, Axonwall Edge UKI v0.20 and DKIM mediation, Glyphrig v0.6.0 Zones studio, and OpenEBS/NetBox K3s fixes plus bridge.ko STP vs RARP analysis](/img/2026-12-14-systems-engineering-pulse.svg)

---

## 1. Only LDAP Code `49` Is a Bad Password — Honest `503`s & the `<=` Revocation Race (`DeckNexus/decknexus`)

When a declarative firewall reconciliation overwrote an ad-hoc live LDAPS (`636`) allow rule between a K3s identity portal and its host-side directory, operators suddenly saw *"Invalid username or password"* (`HTTP 401`) on known-good credentials. Inside `DeckNexus/decknexus`, a bare `catch {}` around `userClient.bind()` had swallowed *every* network timeout, `ENOTFOUND` DNS failure, and TLS handshake error and converted them all into `return null`.

Commit **`718c618`** fixed both that masked outage signal and a subtle same-millisecond session revocation boundary:

```ts
    try {
      await userClient.bind(userDn, password);
    } catch (err: unknown) {
      const code = (err as { code?: unknown; name?: unknown })?.code;
      const name = (err as { name?: unknown })?.name;
      // Only treat LDAP invalid credentials (code 49) as bad username/password.
      // Network, DNS (ENOTFOUND), and TLS errors must propagate as 503 Directory unavailable.
      if (code === 49 || name === 'InvalidCredentialsError') {
        return null;
      }
      throw err;
    }
```

- **Honest `503 Directory authentication unavailable`:** Inside `src/app/api/auth/login/route.ts`, uncaught directory transport errors are now logged (`console.error('[decknexus] LDAP auth error:', err)`) and returned as HTTP `503` instead of masquerading as wrong passwords.
- **Closing the Same-Millisecond `<=` Revocation Race (`src/lib/session.ts`):** When a session was revoked in the exact same millisecond a JWT `iat` fell inside `userRevokedBeforeMs`, changing `tokenIatMs < revokedBefore` to **`tokenIatMs <= revokedBefore`** closes the off-by-one boundary immediately.

![Isometric macro hardware illustration contrasting an authentication beam splitter routing amber transport errors separately from emerald credential checks on the left with twin titanium A/B firmware boot cartridges on the right](/img/2026-12-14-ldap-503-and-edge-uki-slots.jpg)

![Dual-panel technical architecture diagram showing DeckNexus LDAP code 49 vs 503 separation and same-millisecond session revocation on the left with Axonwall v0.20.0 through v0.20.1 Edge UKI and DKIM stack on the right](/img/2026-12-14-ldap-503-and-uki-pipeline.svg)

---

## 2. `axonwall` `v0.19.5` → `v0.20.0` → `v0.20.1`: Edge UKIs, Pure-Go VRRP & DKIM-to-DNS Mediation

Meanwhile in **`axonwall/axonwall`**, three back-to-back releases transformed hardware bootstrapping, cross-plugin mail authentication, and declarative resilience:

- **`v0.20.0` (`dc72cf5a` / `ff65f150`) — WAN-Dedicated Edge UKI & Satellite Engine:** Shipped a pure-Go VRRP stack (`vrrp.go`, `592` lines + `175`-line test suite), `companions.go` (`367` lines), A/B EFI System Partition slot management (`esp_slot.go`), Netlink nftables integration (`nft_netlink.go`), a `591`-line **UKI Builder** (`uki-builder/page.tsx`), a `758`-line **Fleet Exposure Matrix**, and an `875`-line Ink TUI **`K3sClusterView`**.
- **Mail DKIM → DNS-Authority Mediation (`PR #297` / `e8f440a6`, `+521 / -27`):** `mail-gateway` now grants `rspamd`-readable file permissions on generated DKIM keys while automatically mediating DKIM `TXT` records directly into `dns-authority` zones—backed by new integration suites for both compilers, alongside `PRs #294–#296` & `#298` (N-node daemon generalization, secret file modes, and YAML capability domain handling).
- **`v0.20.1` (`eefb0b55` / `71f08936`) — Baking Live Hotfixes into DesiredState & `SessionExpiryGuard`:** Baked the K3s LDAPS (`636`) firewall allow rule directly into `packages/axonwall_lib/src/compile/nft/index.ts` so config convergence never wipes cluster-to-directory auth again, moved the DeckNexus Helm Deployment to `strategy: Recreate`, fixed backup/virt HA edge cases, and added **`SessionExpiryGuard.tsx` (`138` lines)** to catch stale sessions on `/api/*` `401`s, Next.js `next-action` Server Action failures, and `30 s`-throttled tab-focus checks.

---

## 3. `Glyphrig/Glyphrig` `v0.6.0`: Zones Tag Materializer & `glyphrig up` Local Studio (`6d19a47`)

Over in **`Glyphrig/Glyphrig`**, commit **`6d19a47` (`+3,638 / -23` across `20` files)** and release tag **`v0.6.0` (`1d70784`)** shipped a full bidirectional bookmark tagging workflow on top of Git-tracked Markdown bookmarks:

![Isometric macro hardware illustration pairing a branching violet and teal crystalline hierarchy on the left with a brushed-steel network bridge pulsing golden announce waves across an open optical shutter on the right](/img/2026-12-14-zones-tree-and-bridge-rarp.jpg)

- **Pure Core Zones Engine (`tag-tree.ts`, `339` lines + `154`-line tests):** Organizes tags into clean **Zones** (`/tags/[zone]/[tag].astro`) with an explicit `uncategorized/` folder per zone so untagged bookmarks stay tidy without cluttering top-level browser bookmark bars. Security detail: `normalizeGeneratedDir()` explicitly rejects `.`, `..`, and dot-prefixed segments so generated directory config can never traverse outside the bookmark tree, while `stripGeneratedTagFolder()` keeps re-scans idempotent.
- **`glyphrig up` Local Studio & Bidirectional `tags sync`:** Added `studio-server.ts` (`899` lines) + `studio-ui.ts` (`1,129` lines) and `tags-sync.ts` (`165` lines, tested by `351`-line `tags-studio.test.ts`) so local browser bookmark bar changes and Markdown files reconcile cleanly in both directions.

![Dual-panel diagram showing Glyphrig v0.6.0 Zones tag-tree materialization and glyphrig up studio on the left with three K3s pod forensics fixes and Linux bridge.ko 30-second STP vs 1.25-second RARP timeline on the right](/img/2026-12-14-zones-k3s-and-stp-rarp.svg)

---

## 4. Three Kubernetes Cluster Failure Modes Cleared in One Sweep

Clearing out every remaining `CrashLoopBackOff` across a five-node K3s cluster turned up three textbook Kubernetes gotchas worth keeping in every operator's runbook:

| Component | Symptom | Root Cause | Clean Resolution |
| :--- | :--- | :--- | :--- |
| **OpenEBS ZFS LocalPV** | Controller / node daemon crashlooping on RBAC | `ClusterRoleBinding`s targeted `kube-system` while pods ran in `openebs` | Added `openebs` namespace ServiceAccounts (`controller-sa` / `node-sa`) → `5/5` & `2/2 Running` (`0` restarts) |
| **NetBox + Worker** | Readiness `400` + `verifyMount: device already mounted` | `kube-probe` failed `ALLOWED_HOSTS`; worker contended for main `RWO` media PVC | Added `Host: localhost` probe header, switched deployment to `Recreate`, moved worker media to `emptyDir: {}` |
| **K3s `HelmChart` CRD** | Endless stalled `helm-install` jobs in `kube-system` | Passing `oci://` registry URLs into `repo:` (`helm repo add` rejects `oci://`) | Pruned legacy broken CRDs and stale `helm-delete`/`helm-install` jobs |

---

## 5. Inside Linux `bridge.ko`: `0xfe` Host TAP MACs, 30s STP Delays & Community Releases

Finally, a deep dive in **`Tekromancy/blog` (`9d0772c`)** dissected what happens inside `net/bridge` during live KVM migration over direct `10GBase-T` bridges—complete with a `-race`-verified Go sysfs TAP MAC guard and carrier state simulator:

1. **Why Host TAPs Need Distinct `0xfe` Locally Administered MACs:** QEMU/libvirt host TAP interfaces can subtly poison Linux `bridge.ko` Bridge-ID selection and trigger `br_fdb_update()` bounce glitches if their synthetic MACs mirror guest hardware addresses instead of carrying isolated `0xfe` host-side prefixes.
2. **Why Default `30 s` STP Swallows QEMU's `1.25 s` Announce Burst:** When a migrated VM lands on its target host, QEMU fires RARP (`0x8035`) + Gratuitous ARP (`0x0806`) packets for roughly **`1.25 seconds`**. A bridge still walking default STP states (`15 s` listening + `15 s` learning) **drops every single announce frame**, leaving upstream ARP caches stale until idle expiry! Loop-free point-to-point migration bridges belong on `bridge-stp off` + `bridge-fd 0`.

Rounding out upstream activity: `WebHostingCoopTeam/townhall` merged **`PR #14`** (`feat/beta-signup-supabase`) paired with **`WebHostingCoopTeam/blog` `PR #26`**, while `DeployCoop/vigilant-octo-waffle` landed **`PRs #173–#175`** and opened **`PRs #178–#179`**.

---

## Closing Thought

Notice how many *"application bugs"* across this 24-hour log turned out to be **boundary lies**: a socket timeout reported as `"Invalid password"`, a pod running in `openebs` bound under `kube-system`, an un-configured HTTP `Host` header inside a probe, or a 30-second STP timer swallowing a 1.25-second RARP burst. Check the layer directly below the error message first—you will solve twice as many incidents in half the time.
