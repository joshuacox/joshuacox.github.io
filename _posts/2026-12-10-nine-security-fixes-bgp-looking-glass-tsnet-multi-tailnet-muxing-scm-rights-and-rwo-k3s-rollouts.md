---
title: "Nine Security Fixes Before Lunch, Argv-Only BGP Looking Glass, Single-Binary tsnet Multi-Tailnet Muxing, SCM_RIGHTS Socket Passing, and K3s RWO Rollouts"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - security
  - networking
  - kubernetes
  - linux
  - bgp
  - go
photo_url: /img/2026-12-10-nine-fixes-looking-glass-tsnet-banner.jpg
description: "A 24-hour systems-engineering dispatch: unifying Voice and Sovereign AI inside DeckNexus and closing all 9 security audit findings (F-01 through F-09) with Edge CSRF, serialized quarantine locks, and hardened systemd sandboxing; shipping an argv-only FRR BGP Looking Glass plugin alongside HAProxy Edge 443 UI and WireGuard .conf import in Axonwall v0.18.3; multiplexing multiple WireGuard/Headscale tailnets from a single Go tsnet binary with longest-prefix CIDR and PAC routing; dissecting HAProxy dual-stage strict-sni, binary PROXY Protocol v2, and AF_UNIX SCM_RIGHTS hitless reloads; and resolving K3s ReadWriteOnce PVC deadlocks."
---

Shipping a feature in the morning is easy. Auditing it across thirty-seven files by lunch, locking down every CSRF header, device quarantine race, and shell boundary before afternoon traffic arrives—and then untangling why a `ReadWriteOnce` PersistentVolumeClaim deadlocks your cluster rollout at dusk—is where systems engineering actually earns its keep.

Over the past 24 hours, every layer of the stack went through a boundary check: from Next.js Edge Middleware and OpenLDAP quotas, down through Go `argv`-only BGP inspectors and embedded `tsnet` userspace network stacks, right into HAProxy abstract Unix sockets (`abns@`), `SCM_RIGHTS` listener descriptor passing, and Kubernetes scheduling primitives.

![24-Hour Systems Engineering Pulse for Dec 9 to Dec 10, 2026 covering DeckNexus F-01 through F-09 remediation, Axonwall v0.18.3 argv-only BGP Looking Glass, single-binary Go tsnet multi-tailnet muxing, and HAProxy PPv2 / SCM_RIGHTS plus K3s RWO rollouts](/img/2026-12-10-systems-engineering-pulse.svg)

---

## 1. Unifying `DeckNexus` & Closing Audit Findings `F-01`–`F-09` (`DeckNexus/decknexus`)

First up in **`DeckNexus/decknexus`**: commit `a97017d` (`+1,664 / -31` across `20` files) merged WatchTalk device pairing (`/watches`, `/api/watches/*`), SSH key management (`/api/auth/ssh-keys`), and Sovereign AI gateway controls (`/ai`, `/api/ai`) straight into one unified identity & mesh portal.

Immediately after merging features together, a full source security audit uncovered **nine concrete issues (`3 High, 5 Medium, 1 Low`)**—and commit **`9e383ec` (`+1,608 / -223` across `37` files)** closed every single one alongside a `292`-line regression suite (`security.test.ts`), pinned GitHub Actions workflows, and a locked-down non-root systemd unit (`UMask=0077`, `NoNewPrivileges=true`, `CapabilityBoundingSet=`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateDevices=yes`, `RestrictSUIDSGID=true`, `LockPersonality=true`).

![Isometric macro illustration of a dark obsidian crystal security fortress with glowing emerald laser barriers and brass mechanical shutters inspecting luminous cyan fiber routing pathways](/img/2026-12-10-decknexus-audit-and-looking-glass.jpg)

### Edge CSRF Without `node:*` Polyfill Bloat (`src/lib/csrf.ts`)

Finding **F-01 (`High`)** hit every cookie-authenticated mutating `/api/*` endpoint: trusting cookie sessions without strict `Sec-Fetch-Site` + `Origin` + `Content-Type` checks invites same-site cross-origin requests (from sibling subdomains or simple HTML forms). Keeping `verifyCsrfOrigin()` strictly free of `node:*` imports allows Next.js Edge Middleware (`src/middleware.ts`) to reject untrusted requests *before* route handlers even wake up:

```ts
export function verifyCsrfOrigin(req: Request, cfg?: CsrfConfigInput): CsrfCheckResult {
  const method = req.method.toUpperCase();
  if (SAFE_METHODS.has(method)) return { ok: true };

  const secFetchSite = req.headers.get('sec-fetch-site')?.trim().toLowerCase();
  if (secFetchSite && secFetchSite !== 'same-origin') {
    return { ok: false, status: 403, error: 'Cross-origin request blocked' };
  }

  const reqOrigin =
    getOriginFromHeader(req.headers.get('origin')) ||
    getOriginFromHeader(req.headers.get('referer'));
  if (!reqOrigin || !getAllowedOrigins(cfg).has(reqOrigin)) {
    return { ok: false, status: 403, error: 'Origin mismatch' };
  }

  const contentType = req.headers.get('content-type')?.trim().toLowerCase() || '';
  if (hasBody(req, contentType) && !contentType.startsWith('application/json')) {
    return { ok: false, status: 415, error: 'Content-Type must be application/json' };
  }
  return { ok: true };
}
```

### Complete `F-01` → `F-09` Remediation Matrix

| Finding | Severity | Vulnerability / Gap | Architectural Remediation (`9e383ec`) |
| :--- | :---: | :--- | :--- |
| **F-01** | `High` | Same-site / missing-`Origin` CSRF on `/api/*` | Edge-safe `verifyCsrfOrigin()` enforcing `Sec-Fetch-Site=same-origin`, `Origin`, and JSON `Content-Type` |
| **F-02** | `High` | Unconditional self-service SSH key writes | Default `allowSshKeyManagement = false`; strips ANSI/control sequences from key comments |
| **F-03** | `High` | Stale 12h JWT access after LDAP lock/demotion | `SameSite=Strict`, `revokedJtis` (`10K` cap), `revokeAllUserSessions()` cutoff, `30 s` LDAP cache TTL |
| **F-04** | `Medium` | Self-delete + re-enroll quarantine escape | `withDeviceStateLock()` mutex + atomic temp-file `fs.rename()` tracking `originalOwner` |
| **F-05** | `Medium` | Quota bypass via `reusable: true` & pre-minting | Server forces `reusable: false`; counts unused active Pre-Auth keys toward `maxDevicesPerUser` |
| **F-06** | `Medium` | Low-privilege read of full directory/ACL rosters | Scoped non-admin directory & firewall rule serialization |
| **F-07** | `Medium` | Unbounded login brute force + `uid` case mismatch | Bounded `SlidingWindowRateLimiter` (`10,000` key cap) + lowercase LDAP `uid` normalization |
| **F-08** | `Medium` | Concurrent `group-rules.json` race + reserved groups | Locked state mutation + reserved group rejection + `ldaps://` enforced off-loopback |
| **F-09** | `Low` | Unmasked AI bearer key in `GET /api/ai` + 500s | Masked credential responses, sanitized errors, safe ID validation, strict security headers |

![Dual-panel technical architecture diagram comparing DeckNexus F-01 through F-09 hardened security gates on the left with Axonwall argv-only BGP Looking Glass validation pipeline on the right](/img/2026-12-10-security-audit-and-bgp-lg-gates.svg)

---

## 2. Argv-Only BGP Looking Glass, WireGuard `.conf` Import & `v0.18.3` (`axonwall/axonwall`)

Over in **`axonwall/axonwall`**, the day packed a release cut (**`v0.18.3`**, `8c5ca081`), a `1,278`-line infrastructure batch (`0701d7ee`) adding a `719`-line **HAProxy Edge 443 SNI Console**, **`parseWireGuardConf()`** (`wg-quick` `.conf` ingestion into `WireGuardInstanceSchema`), and K3s `node-label` bundle validation, plus CI submodule fixes (`5f266c6b`), registering `decknexus` as a default-enabled built-in plugin (`ad237521`), and pinning its `groupCreationPolicy=disabled` default (`79b3119e`).

The newest security-conscious addition in the tree is the **`bgp-looking-glass`** plugin (commit `2fb20ad9`, `+1,892 / -1` across `31` files), spanning an authenticated operator Console Workbench, an optional public read-only portal (`/lg` + rate-limited `/api/v1/public/*`, 30/min by default), and `axonwalld/engine/looking_glass.go`.

When an upstream transit router in Dallas flaps or drops reachability to your datacenter, the fastest way to separate an upstream BGP/transit fault from a local firewall or Kubernetes CNI regression is running `show bgp`, `traceroute`, and `mtr` directly from the edge. Exposing FRRouting `vtysh` and packet probes (`ping`, `traceroute`, `mtr`) to a web UI—especially an optional public Looking Glass—is historically a command-injection magnet. `BuildLookingGlassCommand()` eliminates shell parsing altogether:

```go
func BuildLookingGlassCommand(req LookingGlassRequest) (string, []string, error) {
	query := strings.ToLower(strings.TrimSpace(req.Query))
	family, err := normalizeLookingGlassFamily(req.Family)
	if err != nil {
		return "", nil, err
	}
	// Every target runs through netip.ParsePrefix / netip.ParseAddr or strict regexes,
	// rejects leading "-" flag smuggling, and executes directly via exec.CommandContext.
	switch query {
	case "bgp_prefix":
		target, err := validateLookingGlassPrefixOrIP(req.Target, family)
		if err != nil { return "", nil, err }
		return "vtysh", []string{"-c", fmt.Sprintf("show bgp %s unicast %s", family, target)}, nil
	case "ping":
		target, err := validateLookingGlassProbeTarget(req.Target, family)
		if err != nil { return "", nil, err }
		return "ping", []string{"-n", "-c", "4", "-W", "2", familyFlag(family), "--", target}, nil
	// ... bgp_summary, bgp_as_path, bgp_community, bgp_neighbor, rpki_status, traceroute, mtr
	}
}
```

Four hard boundaries back that `switch`:
1. **Strict IPv4/IPv6 Parity & No Flag Smuggling:** `netip.ParsePrefix()` and `netip.ParseAddr()` verify family alignment before anything reaches `ping -- <target>`, blocking leading `-` options outright.
2. **Tight Regex Allowlists:** AS-path filters only accept `^[0-9_^$*()|+?.\[\] -]{1,64}$`; BGP communities only match `ASN:VAL` or well-known tokens (`no-export`, `no-advertise`, `local-AS`, `graceful-shutdown`).
3. **Bounded Runtime & Memory:** `context.WithTimeout` caps every command at **`15 s`**, and `RunLookingGlassQuery()` truncates combined stdout/stderr at **`512 KiB`**.
4. **Read-Only Opcodes Only:** `vtysh` arguments are formatted strictly around `show bgp ...` and `show rpki cache-connection` / `prefix-table`.

---

## 3. Single-Binary Multi-Tailnet Multiplexing in Go (`tsnet` + Longest-Prefix CIDR & PAC)

Anyone connecting simultaneously to multiple independent Tailscale and self-hosted Headscale coordination planes quickly runs into a painful Linux limitation: **two kernel `tailscaled` daemons cannot gracefully share ownership of default routing tables, MagicDNS split-DNS entries, and `/etc/resolv.conf` overrides.**

Instead of wrestling with multiple network namespaces or fighting `/etc/resolv.conf` hooks, embedding **N independent `tsnet.Server` instances inside a single Go binary** isolates every overlay cleanly in userspace (`wireguard-go` + `gVisor` netstack per tailnet) while leaving the workstation's primary kernel `tailscale0` daemon completely untouched:

![Dual-panel technical architecture diagram contrasting a single-binary Go tsnet multi-tailnet multiplexer on the left with dual-stage HAProxy SCM_RIGHTS socket passing and K3s RWO PVC rollout fixes on the right](/img/2026-12-10-tsnet-mux-and-edge-lifecycle.svg)

Key architectural mechanics of that userspace multiplexer pattern:
- **Deterministic `Router.Resolve()` Precedence:** Evaluates hostname suffixes first (`.corp-a`, `.lab-b`) and falls back to **longest-prefix CIDR matching** parsed via `netip.ParsePrefix()`, rejecting overlapping duplicate CIDRs across configured networks when saving atomic `0600` TOML configs.
- **Zero-Touch Browser Integration (`GeneratePAC`):** Generates Proxy Auto-Config JavaScript translating IPv4 CIDRs into `isInNet(host, "<net>", "<mask>")` directives so browsers route private overlay subnets through the unified local SOCKS5/HTTP listener without touching host routing tables.
- **Session Cookie-Jar API Automation:** Pairing directly with Headscale portal APIs lets a CLI register, enroll, and sync secondary tailnet nodes programmatically into dedicated userspace state directories—zero extra root daemons required.

![Isometric hardware render of twin cyan, matte-black, and gold anodized server chassis modules with dark heat sinks and precision interconnects over a slate deck](/img/2026-12-10-tsnet-mux-and-scm-rights-handoff.jpg)

---

## 4. Dual-Stage `strict-sni` HAProxy, Binary `PPv2` & `SCM_RIGHTS` Hitless Reloads (`Tekromancy/blog` `d5a4fb0`)

A `778`-line systems deep dive landed **as a draft** in **`Tekromancy/blog` (`d5a4fb0`)** — committed, not yet published — dissecting production HAProxy port-443 internals, complete with verified C (`scm_rights_reload.c`) and Go (`sni_proxyv2_test.go`) proofs:

| Mechanism | Layer & Kernel Primitive | Exact Failure Prevented |
| :--- | :--- | :--- |
| **Dual-Stage `abns@` Split** | `mode tcp` (`req.ssl_sni`) → `abns@https_term` → `strict-sni` | Keeps private keys off Stage 1 and returns `unrecognized_name` instead of leaking a mismatched default certificate |
| **RFC 6125 Wildcard Discipline** | Explicit apex + SAN list in `crt-list` | Prevents silent `CN` errors (`*.example.org` does **not** match apex `example.org` or `a.b.example.org`) |
| **28B+ Binary `PPv2` (`0x21`)** | `send-proxy-v2` + `PP2_TYPE_AUTHORITY` / `PP2_TYPE_SSL` | Preserves true client IP + SNI across L4 passthrough without breaking mTLS or SHA-256 SPKI pins |
| **`accept-proxy` Spoof Boundary** | `abns@` / `0660` Unix socket (or inline `TPROXY`) | Blocks untrusted clients from forging 28 bytes of fake `127.0.0.1` `PPv2` headers |
| **`expose-fd listeners` Reload** | `AF_UNIX` `sendmsg()` + `SCM_RIGHTS` (`-x admin.sock`) | Hands over live bound FDs directly so `sk_ack_backlog` never gets aborted with `RST` during reloads |

Notice the kernel nuance behind `SCM_RIGHTS` reloads: even with `SO_REUSEPORT`, letting an old HAProxy worker close its `:443` listening descriptor tears down any completed or mid-handshake connections waiting inside that old socket's accept queue (`sk_ack_backlog`). Passing **`expose-fd listeners`** over `admin.sock` lets the replacement worker inherit the exact underlying `struct socket` file descriptor atomically—zero dropped `SYN`s under load.

---

## 5. Containerizing the Portal onto K3s: Non-Root Images, `Recreate` & Multi-Node Image Pulls

Rounding out the last 24 hours, the DeckNexus portal shipped its K3s packaging — a non-root multi-stage Dockerfile (`USER 1000:1000`) and a full Helm chart — inside the same Axonwall commit that delivered the Looking Glass (`2fb20ad9`), alongside upstream **`Eluvixrouter/eluvix`** vLLM offload and recipes work (`e020a78` — `vllm-offload.ts` +164/-20, `vllm-recipes.ts`) plus a duplicate-`apiKey` test fix (`cbf6a42`) and **`DeployCoop/vigilante`** committing its full `BaaRai/ARTEX` integration (`df9c3be`).

That chart — `localhost:5001` image registry, `2Gi` `ReadWriteOnce` PVC, `runAsUser: 1000` with `capabilities.drop: [ALL]` — exposed **three universal day-two K3s gotchas**:

1. **`RollingUpdate` + `ReadWriteOnce` PVC Deadlock:** A `Deployment` mounting a `2Gi` `ReadWriteOnce` PersistentVolumeClaim stalls permanently in `ContainerCreating` during `RollingUpdate` if both the outgoing and incoming pods schedule together or contend for the single-writer volume lock — and the chart as shipped sets no `strategy`, so it still defaults to `RollingUpdate`. Switching `strategy.type` to **`Recreate`** is the fix: the old pod unmounts cleanly before its replacement mounts the disk.
2. **Loopback Registries on Multi-Node Clusters:** Pushing an image to `localhost:5001` works on the control-plane node and immediately throws `ErrImagePull` on separate worker nodes unless the registry is cluster-routable or the OCI archive is imported directly into each worker's `containerd` store.
3. **Pod CIDR (`10.42.0.0/16`) vs. Host Firewalls & VRRP VIPs:** Once workloads leave bare-metal systemd and move into K3s pods behind `keepalived` floating VIPs, host `nftables` `input` rules allowing `ldaps://:636` or internal inference gateways must explicitly cover the Kubernetes Pod CIDR (`10.42.0.0/16`)—otherwise local TLS probes succeed on the host while pod-originated connections silently time out. (And when external reachability simultaneously vanishes right after a rollout, checking an edge Looking Glass saves you from blaming your own `nftables` rules for what turns out to be an upstream router issue in Dallas!)

---

## Closing Thought

Every complex bug we untangled over these past 24 hours—from a `12`-hour stateless JWT outliving an LDAP deletion, to a `-`-prefixed BGP target probing CLI flags, to a `RollingUpdate` pod waiting forever on an `RWO` volume lock—was a **lifecycle assumption** hiding at a boundary. Name the invariant explicitly, enforce it before execution starts, and the whole distributed stack breathes easier.
