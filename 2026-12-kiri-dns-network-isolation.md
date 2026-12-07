---
layout: default
title: "Kiri: the guest DNS resolver forwarded names out of --internal networks and answered other networks on their gateways"
description: "Notes on GHSA-7x2g-c7pw-mpc6 in libracoder/kiri. The resolver at 127.0.0.11 forwarded unknown names upstream for containers that were only on --internal networks, and the per-network gateway listener answered queries that arrived from other bridges. Fixed in 0.3.0."
date: 2026-12-07
---

# Kiri: the guest DNS resolver forwarded names out of --internal networks and answered other networks on their gateways

**Advisory:** [GHSA-7x2g-c7pw-mpc6](https://github.com/libracoder/kiri/security/advisories/GHSA-7x2g-c7pw-mpc6) (published 2026-12-04)
**Product:** `kiri`, affected `<= 0.2.2`, patched in 0.3.0
**Weakness:** CWE-668 and CWE-693, CVSS 3.1 `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N` (Medium)

[Kiri](https://github.com/libracoder/kiri) runs Docker-compatible containers in a small VM on macOS, Windows and Linux. User networks behave like Docker's. Containers on different networks cannot reach each other, and a container on an `--internal` network has no route out of the VM. An agent inside the VM (`crates/kiri-init`) also serves DNS, so containers can find each other by name.

## Root cause

Two parts of that resolver (`crates/kiri-init/src/linux/dns.rs`) did not follow the network rules the rest of the guest enforces.

The first was forwarding. Every container asks 127.0.0.11, and the resolver sends any name it does not know to the VM's upstream resolver, or to the container's `--dns` servers, and relays the answer. It did that for every container, including one attached only to `--internal` networks. The daemon already told the guest which networks were internal, and the guest used that to leave out the default route. The `Dns` type never received it, so `forward` had nothing to check. A container with no route out still had a two-way channel through DNS. Code in it could put data into the names it looked up under a domain whose name server someone else runs, and read data back from the answers. Docker had the same problem as [CVE-2024-29018](https://github.com/advisories/GHSA-mq39-4gv4-mvpx) and stopped forwarding for internal-only containers in 26.0.

The second was the gateway listener. For each user network the agent also answers DNS on that network's bridge gateway, for example 172.19.0.1:53. The gateway is an address of the VM itself, so a container on another network could reach it through its own gateway, and the input filter only dropped 127/8. The socket did not look at which bridge a query came in on. Any container could therefore ask the gateway of any other network, internal ones included, for the names, aliases and addresses on it. It still could not connect to those containers. Names such as `db`, `redis` or a Compose service name are easy to guess, so the lookup alone tells an attacker what is running elsewhere. Docker's resolver listens only at 127.0.0.11 inside each container and has no such listener.

Both cases need only code running in one container and a setup with an `--internal` network or with two user networks. No other option is involved.

## Fix

The fix landed in [#1013](https://github.com/libracoder/kiri/pull/1013), merged on 2026-11-28 as [`67808ef8b0`](https://github.com/libracoder/kiri/commit/67808ef8b038071ccef261f97ac9b5f621878eac), and shipped in 0.3.0.

- `Dns` now keeps the set of bridges that belong to internal networks (`set_internal`). Before forwarding, `internal_only` checks whether every network a server answers for is internal, and if so the resolver replies `REFUSED` over UDP and TCP without forwarding anything. The check runs before custom `--dns` servers and AAAA handling, so neither path goes around it. A container's own names and the host names still resolve.
- Each gateway DNS listener, UDP and TCP, is bound to its own bridge with `SO_BINDTODEVICE`, so it only sees queries that arrived on that bridge.

The same pull request also tightened the nftables rules for internal networks under a separate advisory.

## What I took from it

- An isolation feature is only as strong as every service that sits on both sides of it. Here the packet filter did its job, and the resolver, which lives in the VM and so is reachable from every network, carried data across anyway.
- When the information needed for a check already exists elsewhere in the code (the daemon sent `internal=1` and the routing code used it), the gap is usually one component that was never handed that flag. Following the flag through every consumer is a quick way to look for this class.
- A listener on a shared address needs to check where a request came from. Binding the socket to its interface is a short fix that does not depend on firewall rules staying correct.

Thanks to the Kiri maintainers for fixing both parts in one release and for publishing the advisory with credit.
