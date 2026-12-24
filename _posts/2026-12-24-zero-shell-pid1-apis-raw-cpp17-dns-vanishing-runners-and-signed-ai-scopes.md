---
title: "Zero-Shell PID 1 APIs, Raw C++17 DNS Packets, Vanishing Runners, and Signed AI Scopes"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - cpp
  - go
  - networking
  - security
  - ci-cd
photo_url: /img/2026-12-24-uki-pid1-raw-dns-ci-manifests-banner.jpg
description: "Four sharp engineering stories from the past 24 hours: designing a dual-mode mTLS API for a zero-shell Go PID 1 UKI, hand-crafting raw UDP DNS packets in C++17 to hunt short domains, why continue-on-error can't catch vanishing macOS runners, and HMAC-signed ScopeManifests for domain-isolated AI memory."
---

Every good day of systems engineering jumps across wildly different altitudes. Over the past 24 hours that meant designing the API for a zero-shell Go PID 1 kernel image, hand-packing 12-byte UDP DNS headers in C++17, discovering why GitHub Actions refuses to forgive a runner that never shows up, and designing cryptographic scope manifests so an AI assistant doesn't accidentally mix personal health notes with work projects.

Here are the four stories worth keeping.

![Overview of four stories: designing a dual-mode mTLS API for a zero-shell Go PID 1 UKI, hand-crafted raw UDP DNS packets in C++17, GitHub Actions zero-step cancellations, and HMAC-signed ScopeManifests](/img/2026-12-24-systems-engineering-pulse.svg)

---

## 1. Designing a Dual-Mode mTLS API for a Zero-Shell Go PID 1

If you want a firewall kernel image with no shell, no Node.js runtime, and no bloated userspace, you still need a clean way to configure it. That was the design question on the table this week for [`axonwall/axonwall`](https://github.com/axonwall/axonwall): split the project so the pure-Go (`CGO_ENABLED=0`) PID 1 Unified Kernel Image is the product proper — with a full API for interacting with it and docs for building custom UKIs around the Go binary plus your own binaries — while the richer control panel becomes a compliant configurator that talks to that API instead of reaching inside.

To be clear about status: this is a design direction, not a shipped feature. No such API has landed in the repo yet. But the shape worth keeping is already sharp:

- **One `http.Handler`, two transports:** The same in-memory HTTP contract should be reachable standalone over inbound TLS 1.3 with mTLS or a constant-time-compared bearer token, *or* tunneled over an outbound mTLS WebSocket when the box pairs to a hub — so standalone use, hub management, and dry-run previews all exercise identical code paths.
- **Deadman rollback carries over:** The ecosystem already has a confirm-or-revert pattern for staged config changes; a PID 1 API needs the same guarantee, because a firewall rule that locks you out of the box that enforces it is the oldest own-goal in networking.
- **Custom binaries, declared not dropped in:** If users bake extra static binaries into their UKI, they should be declared in a manifest and confined to known paths — inspectable and toggleable, never a shell in disguise.

> **Takeaway:** Draw the API boundary first and make every client — panel, CLI, hub tunnel — a peer of it. The split only works if the small, shell-free core is genuinely sufficient on its own.

---

## 2. Hand-Crafting 12-Byte UDP DNS Packets in C++17 to Hunt Short Domains

Shelling out to `dig` or hammering `getaddrinfo()` to check thousands of 2–5 letter domain names crawls. So [`joshuacox/namgen`](https://github.com/joshuacox/namgen) gained a native C++17 brute-forcer (`src/domain_bruteforce.cpp`) wired straight into both the CLI (`--bruteforce-domains`) and the Naming Oracle web chat:

- **Prune junk first:** `isPronounceable` requires a vowel, drops runs of 3+ consecutive consonants or vowels, and skips awkward leading doubles like `qq`, `xx`, `jj`, `vv`, or `ww`.
- **Raw 12-byte RFC 1035 NS queries:** Construct the DNS packet directly over non-blocking `SOCK_DGRAM` + `poll()`, rotating queries across public resolvers (`1.1.1.1`, `8.8.8.8`, `9.9.9.9`, and friends).
- **Verify only candidates:** Treat `NXDOMAIN` or empty `NOERROR` responses as leads, then double-check only those hits against cached TLD WHOIS servers (`whois.verisign-grs.com`, `whois.nic.io`, etc.). Contextual help (`./namgen --bruteforce-domains --help`) and `-v` `checked`/`found` counts on `stderr` keep runs pleasant to inspect.

```cpp
int rcode = buf[3] & 0x0F;
uint16_t ancount = static_cast<uint16_t>((buf[6] << 8) | buf[7]);
uint16_t nscount = static_cast<uint16_t>((buf[8] << 8) | buf[9]);

if (rcode == 3) return 1;                             // NXDOMAIN
if (rcode == 0 && ancount == 0 && nscount == 0) return 1; // empty NOERROR
if (rcode == 0 && (ancount > 0 || nscount > 0)) return 0; // likely taken
return -1;
```

![Dark isometric hardware cutaway showing a zero-shell brushed-titanium compute monolith splitting a glowing cyan ring into direct and tunneled optical conduits on the left, and rapid emerald optical packet streams fanning out toward three crystalline resolver prisms on the right](/img/2026-12-24-zero-shell-uki-and-udp-dns-packets.jpg)

![Side-by-side diagram showing the proposed dual-mode pure-Go UKI PID 1 http.Handler design on the left and the three-stage C++17 raw UDP DNS and WHOIS pipeline on the right](/img/2026-12-24-uki-dual-mode-and-raw-dns.svg)

---

## 3. Infrastructure Surprise: Vanishing macOS Runners

### Why `continue-on-error` Won't Save You From Queue Cancellations
Over in [`Eluvixrouter/eluvix`](https://github.com/Eluvixrouter/eluvix), hosted macOS `arm64` GitHub Actions runners kept cancelling after 15 minutes in queue with **zero steps run**—turning PRs red without a single line of bad code.

The surprising part ([PR #82](https://github.com/Eluvixrouter/eluvix/pull/82)): putting `continue-on-error: true` on the job **does not absorb a runner-acquisition cancellation**. Because the runner never starts, there is no step failure for `continue-on-error` to forgive! Moving the macOS build into a conditional matrix (tags and release dispatches only) stopped the false reds. Right behind it, [PR #84](https://github.com/Eluvixrouter/eluvix/pull/84) caught an even sneakier CI gap: three workspace packages were *built* on every push without ever running their unit suites—quietly hiding a red secret-redaction test.


---

## 4. HMAC-Signed `ScopeManifest`s So AI Memory Never Bleeds Across Domains

When one assistant helps with work projects, personal notes, family logistics, *and* health records, "just stuff everything into one vector store" is a privacy disaster waiting to happen. Stacked PRs [`Eluvixrouter/eluvix#86`](https://github.com/Eluvixrouter/eluvix/pull/86) (merged this morning) and [`#87`](https://github.com/Eluvixrouter/eluvix/pull/87) borrow a capability-kernel idea instead:

- **Server-minted HMAC-SHA256 manifests:** Every session mints a canonical JSON `ScopeManifest` intersecting proved identity scopes with a domain template (`12h` default, `7d` max). Private scopes fail closed (`health` requires `domain:health`; `family` requires `domain:family`—zero silent downgrade).
- **Zero widening, zero carryover:** Child manifests are clamped to their parent (`assertManifestSubset` throws on widening), and switching domains closes and re-mints so context packets never leak across scopes.
- **Remember episodically, promote deliberately:** An ownership/RLS-shaped `(owner_id, scope)` SQLite store captures episodic context per user, promotes facts to durable memory only on an explicit tap, forgets on word, and queues ambiguous facts in a debrief backlog.



---

## Quick Recap

| Story | What Went Wrong / Challenge | The Fix |
| :--- | :--- | :--- |
| **Zero-shell PID 1 API (design)** | Configure a shell-free UKI without bloating userspace | Proposed split: one Go `http.Handler` (TLS 1.3 or WS tunnel) + deadman rollback |
| **C++17 raw UDP DNS** | `dig` / `getaddrinfo` too slow for 2–5L domain scans | Raw 12-byte RFC 1035 `SOCK_DGRAM` + `poll()` + WHOIS verify |
| **Vanishing macOS runners** | Zero-step macOS cancels | Tag-only macOS matrix + hidden test audit |
| **Signed AI scopes** | One flat memory store leaks context across domains | HMAC-SHA256 `ScopeManifest`, fail-closed private scopes, tap promote |

## Three Rules to Keep

- **Don't count on `continue-on-error` for missing runners.** If zero steps run, GitHub still marks the check failed—gate flaky OS legs at the matrix level instead.
- **Enforce memory boundaries with math, not prompts.** Signed, expiring manifests that throw on widening beat "please don't mix scopes" every time.
