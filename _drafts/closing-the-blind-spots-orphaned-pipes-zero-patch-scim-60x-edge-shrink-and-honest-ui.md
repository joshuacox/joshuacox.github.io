---
title: "Closing the Blind Spots: 7 Orphaned Pipes, Zero-Patch OIDC/SCIM Bridges, a 60x Firewall Shrink, and When Exit Code 0 Lies"
published: false
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - ai-agents
  - security
  - kubernetes
  - linux
  - networking
  - devops
photo_url: /img/2026-12-03-closing-the-blind-spots-banner.jpg
description: "A 24-hour systems-engineering dispatch: diagnosing a 5h47m silent CI hang caused by 7 leaked child-process stdio pipes and a discarded TypeScript error type, bridging OpenLDAP to an OIDC+SCIM 2.0 SOC with zero upstream patches via deterministic protobuf subject pre-linking, shrinking a 15 GiB legacy router VM into a 256 MiB declarative Edge UKI with a 60-second dual-disk BIOS rollback, fixing all 44 findings in a brutal web accessibility and honesty audit, and discovering why an autonomous coding CLI can retry for 72 seconds against a dead gateway and still exit 0."
---

The worst bugs in systems engineering do not crash loudly. They smile, print something reassuring—or nothing at all—and quietly hold the door open for five hours and forty-seven minutes.

An autonomous agent worker dies in **0.1 seconds** on a rejected credential, throws the error reason into an `unknown` void, leaves **seven orphaned child processes** clutching open stdio pipes, and pins a Node.js event loop alive until CI mercy-kills the runner at minute 350. A web app ships a gorgeous multi-theme picker while **zero** components actually read `var(--theme-*)`. A coding CLI retries a dead inference gateway thirteen times over 72 seconds, edits zero lines of code, and politely returns **exit code `0`**.

Over the past 24 hours, six engineering tracks converged on one uncompromising rule: **close every blind spot.** Narrow the error type instead of swallowing it. Close every handle in a `finally` block. Compose open identity protocols instead of forking upstream code. Shrink the data plane by 60× while keeping a 60-second hardware rollback. Make demo telemetry honest. And never, *ever* trust `$? == 0` when the git diff is empty.

Here is the full 24-hour systems-engineering pulse before we pop the hood on each track:

![24-Hour Systems Engineering Pulse for Dec 2 to Dec 3, 2026 covering Agent Factory Watchdog, Zero-Patch LDAP to SOC Federation, 4-Plane AuthZ Taxonomy, Declarative Edge Cutover, 44-Finding Web Overhaul, and CLI Harness Reality Checks](/img/2026-12-03-systems-pulse-radar.svg)

---

## 1. Anatomy of a 5-Hour-47-Minute Ghost Hang (`9 − 2 = 7` Orphaned Pipes)

If you run automated agent factories in CI, there is nothing eerier than a scheduled tick that produces **no PR, no branch, no issue comment, and no telemetry**—just a flatline log followed by a runner timeout nearly six hours later.

Digging into two consecutive failed ticks on `axonwall/vigil-factory` (PR #1, `+1,880 / -537`, bumping the suite from 488 to **515/515 passing tests**) uncovered a textbook two-stage failure cascade where two small shortcuts multiplied into a total blackout:

1. **Blind Spot #1 — Throwing the Error Away:** The worker SDK actually returned a structured turn outcome carrying `error.kind`, `error.message`, and a failure reason (most likely `authRequired` from a rejected or mis-scoped API key). Unfortunately, the wrapper interface typed `outcome.params` as `unknown` and read only the terminal state and duration. That turned a crisp `authRequired: API key rejected (401)` into the completely unhelpful log line: *"gave no reason."*
2. **Blind Spot #2 — Open Stdio Pipes Forever:** `worker.done()` lived inside `finally` blocks for only *some* pipeline phases (`review`, `deps`, `security`, `handback`)—and was missing from `groom`, `simplify`, `goal`, `implement`, `selector`, `environment`, and `bootCheck`. Across a tick, **9 worker sessions launched, 2 closed, and 7 child binaries stayed orphaned**. Because their stdio pipes remained open and referenced, Node's event loop could *never* drain—meaning even a 100% *successful* tick would have hung until the 350-minute CI guillotine dropped, preventing the telemetry-persistence step from ever running!

![Isometric cutaway illustration showing a stalled clockwork event-loop ring tangled by seven sparking crimson-orange glass exhaust pipes transitioning into an emerald-and-cyan circuit-breaker manifold with brass valves, a glowing ruby diagnostic prism, and a luminous cyan fallback rail](/img/2026-12-03-orphan-pipes-fallback-chain.jpg)

### Fixing Both Halves: Structured Diagnostics, `closeAll()`, and a Selective `FallbackWorker`

Just catching the leak wasn't enough—if the primary runtime's credentials expire or its binary fails to spawn, an autonomous factory shouldn't burn nine sessions slamming into the same brick wall. The fix landed as two surgical layers:

- **Narrowed `TurnOutcome` & Total Cleanup:** Every phase now wraps session lifetimes in `finally { worker.done() }`, `tick()` calls `worker.closeAll?.()` in a top-level `finally` and emits a **5-minute liveness heartbeat**, and `cli.ts` arms a post-`main()` exit watchdog so no lingering descriptor can hijack a CI runner again.
- **Machine-Wide vs. Prompt-Specific Runtime Fallback (`FallbackWorker`):** Wrapping an ordered chain of runtimes sounds simple until you think about *when* to switch. If a single gnarly prompt blows past `stepLimit` or `contextOverflow`, switching runtimes poisons a healthy worker for the rest of the tick! So the fallback router draws a razor-sharp boundary:

```typescript
// Switch runtimes ONLY on machine-wide / infrastructure failures,
// NEVER on prompt-local failures like stepLimit or contextOverflow.
const MACHINE_WIDE_FAILURES = new Set<FailureKind>([
  'authRequired',
  'launchError',
  'workflowLaunchError',
  'configError',
  'environmentError',
  'modelError',
  'projectionError',
  'logError',
]);
```

Each runtime in the chain is tried at most once per tick, active sessions stay pinned to the worker that spawned them (only *new* `start()` calls move), every transition writes a structured `worker-switch` telemetry record, and once the chain is exhausted new `start()` calls fail fast immediately.

![Architecture diagram showing the 5 hour 47 minute silent hang from 7 orphaned stdio pipes on the left and the FallbackWorker machine-wide vs prompt-specific failure triage state machine on the right](/img/2026-12-03-factory-hang-and-fallback-state-machine.svg)

---

## 2. Zero-Patch Identity Federation: Bridging OpenLDAP to an OIDC + SCIM 2.0 SOC

Identity architecture debates go off the rails fast because engineers keep treating "auth" as one monolithic box. That insight anchored an 867-line deep dive drafted yesterday (tracing the arc from X.500 and Microsoft's 1999 embrace-and-extend Active Directory Kerberos PAC fork all the way through Keycloak, Authentik, Zitadel, FreeIPA, Kanidm, Dex, OpenFGA, and Kubernetes v1.34+ `AuthenticationConfiguration` / `AuthorizationConfiguration` CEL).

When you separate the **four control-plane layers**, every integration question snaps into focus:

| Layer | Responsibility | Typical Engine |
| :--- | :--- | :--- |
| **1. Identity Store** | System of record for principals, groups, POSIX UIDs/GIDs, lock state | OpenLDAP, Active Directory, FreeIPA |
| **2. AuthN Broker (IdP)** | Proves identity (passkeys, LDAP bind, mTLS/SPIFFE) & mints signed tokens | Dex, Keycloak, Authentik, Zitadel |
| **3. Claims & PEP** | Projects scoped claims, strips toxic attributes, enforces ingress policy | Envoy `ext_authz`, ForwardAuth, OIDC proxy |
| **4. AuthZ Engine (PDP)** | Evaluates *"can principal `P` do verb `V` on resource `R`?"* | K8s RBAC/CEL, OPA, OpenFGA / Zanzibar ReBAC |

Immediately after writing the theory, we had to prove it in code: **how do you deeply integrate an OpenLDAP directory with a modern SOC platform that has *no* native LDAP client?**

The tempting trap is syncing password hashes or maintaining a custom fork of the SOC server. **Don't do either!** When an upstream app stores local credentials as Fernet-peppered PBKDF2-SHA256, copying OpenLDAP `{SSHA}` hashes is both cryptographically incompatible and an operational nightmare—and maintaining a fork means fighting merge conflicts on every upstream release.

![Isometric cutaway illustration showing a glowing amber geometric directory tree inside an archival glass vault beaming into a floating ultraviolet cryptographic prism with interlocking rings that refracts cyan-and-emerald tokens across a suspension bridge into an emerald hexagonal operations citadel](/img/2026-12-03-zero-patch-oidc-scim-bridge.jpg)

### The Trick That Makes OIDC + SCIM 2.0 Click With Zero Duplicate Accounts

Instead of touching a single line of the upstream SOC repository (`git status` completely clean!), we composed its native **OIDC SSO** and **SCIM 2.0 Directory Sync** endpoints with an in-cluster **Dex** OIDC-to-LDAP bridge:

1. **POSIX Group Gate:** Membership is governed cleanly by a dedicated OpenLDAP POSIX group (`!locked && memberOf('vigil')`), keeping directory lifecycle state as the single source of truth.
2. **Deterministic Protobuf `sub` Pre-Linking:** Here is the subtle systems-engineering detail that separates seamless SSO from duplicate-account chaos. When a user logs in through Dex via OIDC, Dex mints an ID token whose `sub` claim is an unpadded base64url-encoded protobuf message (`IDTokenSubject { user_id = uid, conn_id = "axonwall-ldap" }`). By implementing `EncodeDexSubject` deterministically in the SCIM 2.0 reconciler and writing that exact value into each provisioned user's SCIM `externalId`, the user's very first OIDC sign-in binds straight onto their pre-provisioned SCIM account—complete with mapped RBAC roles (`*-admin → Admin`, `*-operator → Analyst`, `*-readonly → Viewer`) and a separate break-glass local admin preserved for IdP outage recovery!
3. **Hybrid Sync Triggers (Real-Time + Self-Healing):**
   - **Spin-up bootstrap:** Generates CA bundles, wires Dex + Helm secrets, runs initial SCIM sync, and deploys a `*/2 * * * *` reconciliation CronJob.
   - **Event-driven real-time sync:** Directory mutations (`CreateUser`, `UpdateUser`, `DeleteUser`) trigger a **500 ms debounced** SCIM 2.0 reconciliation loop so group additions and revocations propagate in under a second without storming the API.
   - **On-demand operator hooks:** Exposed cleanly across CLI, HTTP API, and MCP tools.

*(Side ergonomics bonus in the same sprint: we staked out a wonderfully memorable local dev port—**`1984`**—for the security console and removed a slow pre-commit code-graph indexer hook that had been turning quick commits into coffee breaks.)*

---

## 3. Declarative Firewall Migration: Real-World XML Edge Cases, a 60× Edge Shrink, and the 60-Second Rollback Rule

Synthetic test fixtures are polite. Real-world firewalls that have accumulated years of organic configuration—nearly a hundred static DHCP reservations, forty reverse-proxy backends, mixed Dnsmasq/Unbound DNS overrides, WireGuard peer meshes, and legacy NAT rule associations—are *not*.

Running an end-to-end **non-destructive migration audit** from a production-style OPNsense XML configuration into a schema-validated declarative firewall compiler (`nftables` + Kea DHCP4 + Unbound + HAProxy + WireGuard + Hosted Edge UKI) flushed out a treasure trove of real-world edge cases that now live permanently in **367 passing compiler & importer unit tests** across 56 test files:

- **XML Importer Battle-Hardening:** Skipping BSD pseudo-groups (`lo0`, `openvpn`, `wireguard`) so they don't pollute interface definitions; auto-disabling empty `external` blocklist aliases instead of blowing up `nft` set compilation; resolving `<associated-rule-id>` links, comma-separated rule interfaces, `<local-port>` redirects, and alias-backed NAT targets; consolidating Dnsmasq and Unbound host overrides; and emitting HAProxy HSTS headers, `userlist` Basic Auth ACLs, and backend TLS flags (`ssl` / `verify none`).
- **Shrinking the Data Plane by ~60×:** A traditional full-OS router VM easily eats **2 vCPUs and 15 GiB of RAM**. Compiling the same perimeter topology into a minimal immutable **Hosted Edge Unified Kernel Image (UKI)** brings the edge data plane down to **1 vCPU and 256 MiB of RAM** (~1.7% of the legacy memory footprint!). Getting it wired cleanly end-to-end required:
  - Injecting cloud-init `user-data` / `meta-data` via QEMU `fw_cfg` (`fwCfgFiles`).
  - Enforcing strict `lan.hostDevices` bridge isolation so optional routed NICs never leak onto `br-lan`.
  - Automatically deriving downstream return routes into the Edge VM's `user-data` *without* polluting host `netdev` configs.
  - Scoping satellite WAN masquerade rules strictly to `meta nfproto ipv4` so native IPv6 prefixes don't get mangled.

![Dual-panel architecture diagram showing Zero-Patch OpenLDAP to OIDC and SCIM 2.0 SOC Federation on the left, and Legacy Router VM to 256 MiB Compiled Hosted Edge UKI migration with 60-second dual-disk BIOS rollback on the right](/img/2026-12-03-ldap-dex-scim-and-edge-cutover.svg)

### The Golden Cutover Rule: Never Overwrite Your Live Boot Disk

Even when every single generated config file (`nftables`, Kea, Unbound, HAProxy, WireGuard) validates with **0 errors and 0 warnings**, Layer 2/3 hardware cutovers have a way of surprising you—an unexpected ISP MAC lock, an unmigrated DHCPv6 prefix-delegation loop, or a forgotten legacy listener port.

The simplest zero-anxiety pattern for bare-metal network cutovers: **treat your original boot drive as read-only insurance.** When a host has a secondary SSD (or a degraded mirror whose second drive is idle), install the new declarative stack *exclusively* onto the spare disk and leave the original NVMe completely untouched. If anything at all misbehaves during cutover, flipping the BIOS boot order back to Disk A restores the previous router, VMs, and full network state in **~60 seconds flat**.

---

## 4. The 44-Finding Web Audit: From `8/20 Poor` & Zero-Consumer Theme Tokens to Radical UI Honesty

Backend and kernel engineers sometimes treat marketing sites and interactive web demos as decorative afterthoughts—right up until a rigorous source audit scores the site **8/20 (Poor)** with **44 concrete findings** (21 P1, 17 P2, 6 P3).

In `axonwall/axonwall.com` PR #1 (`+5,673 / -4,931` across **59 files**, 4 grouped commits, all 29 static routes building green), every single one of those 44 findings got fixed—and the failure modes are worth tattooing onto every Next.js / Tailwind codebase:

1. **The Ghost Theme Switcher (Zero Consumers!):** The site shipped a polished theme selector—while **zero** components across shell, landing, demo, or docs actually consumed `var(--theme-*)` CSS custom properties! Clicking a theme changed almost nothing. Migrating all surfaces onto `@theme inline` tokens plus a pre-paint bootstrap script eliminated both the dead switcher *and* first-paint theme flash (FOUC).
2. **Real WAI-ARIA & Numerical WCAG Math:** Added a `#main-content` skip link, global `:focus-visible` rings, proper modal `role="dialog"` with focus traps + Escape + focus return, `prefers-reduced-motion` gating, and verified **≥ 4.5:1 contrast** programmatically across Crimson, Solarized Light/Dark, Catppuccin Latte, and Gruvbox Light—catching classic traps like white-on-emerald hovering at a dismal `~2.6:1`.
3. **Dropping Top-Level `'use client'` Bloat:** Removing `'use client'` from the landing page turned it back into fast React Server Components with focused client islands, while code-splitting non-default demo sandboxes via `next/dynamic`, dropping expensive navbar `backdrop-blur`, and pausing HUD timers when the tab is hidden.
4. **Radical UI Honesty:** This is my favorite fix of the batch. Fake "live" dashboards erode trust faster than an ugly design ever could. Every simulated HUD metric, non-functional placeholder WireGuard QR code, heuristic sinkhole tester, and scripted demo AI Copilot response is now explicitly labelled as simulated demo data.

---

## 5. Harness Engineering Reality Check: When Exit Code `0` Lies

Wrapping up the day over in `Eluvixrouter/eluvix` (PR #49 merged), Phase 1 landed to make the autonomous coding CLI **`CrewsAIdarr` (`cai`)** a first-class client of the Eluvix local AI router—complete with a Configurator tab, updated docs, and a live operator verification runbook.

Writing that runbook by verifying every flag against actual source code and live runs—rather than trusting README folklore—turned up four classic CLI harness traps that bite anyone orchestrating coding agents programmatically:

| Harness Assumption | What Actually Happened Live | Defensive Rule |
| :--- | :--- | :--- |
| **"Exit code `0` means the edit succeeded."** | Pointed at a dead gateway, the CLI retried ~13 times (~72 s wall clock) and then **exited `0` with zero file edits!** | Never treat `$? == 0` as pass/fail. **The `git diff` is the source of truth.** |
| **"Pipe `--list-models` to `grep`."** | With stdout piped, the Textual TUI IO layer silently swallowed all output until `--linear-output` (or `TUI=false`) was passed. | Always force linear/non-TTY output flags in scripted agent harnesses. |
| **"Snake_case and kebab-case config keys are interchangeable."** | Snake-case YAML keys (`openai_api_base:`) were rejected at startup as unrecognized args; only kebab-case (`openai-api-base:`) parses. | Validate generated config templates against the binary's actual parser. |
| **"A `302` redirect on `:3580/v1` is harmless."** | HTTP clients frequently drop or downgrade `POST` bodies/methods across `302` redirects (just like `301` strips `Authorization` headers!). | Flag redirect listeners explicitly and target the canonical inference port directly. |

---

## The Takeaway: Build Systems That Refuse to Lie to You

Look across all five tracks from the last 24 hours and the same engineering philosophy echoes from Ring 3 all the way to the browser DOM:

- **In autonomous CI factories:** Never type error outcomes as `unknown`, never forget `finally { done() }`, and separate machine-wide failures from prompt-local failures before touching a fallback chain.
- **In identity & security operations:** Separate Identity Store, AuthN Broker, PEP, and PDP—and compose OIDC + deterministic SCIM 2.0 pre-linking so you never patch upstream apps or copy password hashes.
- **In declarative networking:** Stress-test compilers against gnarly real-world XML, shrink the edge data plane to a 256 MiB immutable UKI, and always keep an untouched boot disk one BIOS toggle away.
- **In UIs & CLI harnesses:** Wire the CSS tokens you promise, label simulated demos honestly, and verify the git diff instead of trusting a polite exit code `0`.

Every blind spot you close today is a 350-minute ghost hang you never have to debug tomorrow.
