---
date: 2026-12-19
slug: progress-0.4.4
title: "Where 0.4.4 stands: 37 known false passes in 0.4.3, 18 fixed so far"
description: "Testing for 0.4.4 found 37 ways 0.4.3 can report a pass it shouldn't. 18 are fixed for 0.4.4 and 19 are still open. 0.4.4 ships only when none is left. Until then, read these 0.4.3 passes as unconfirmed."
categories:
  - Findings
---

# Where 0.4.4 stands: 37 known false passes in 0.4.3, 18 fixed so far

It has been three weeks since 0.4.3, so here is what we are doing and what we found.

Testing for 0.4.4 found **37 ways 0.4.3 can report "passed" when it shouldn't**. 18 are fixed for 0.4.4. 19 are still open. Some of them were already in 0.4.3's list of known limits, and the rest were found since. **0.4.4 will not ship with a known false pass:** each one gets a fix, or the check refuses to give a verdict (exit `2`) where we can't prove it right. Until 0.4.4 ships, treat a 0.4.3 pass on the checks listed below as unconfirmed.

<!-- more -->

## What the work is

Since 0.4.3 we have been running mutation testing over every module that reads router state or judges a check. A small change is planted in the code. If every test still passes, that change could hide a false pass, so either a test is added that catches it or someone has to argue in writing why it can't change a verdict. Most of the findings below came from this work, and from adversarial reviews of the arguments. 9 of 11 mutation batches are merged. Then come the last review round, the full recorded-lab corpus, live labs on every supported OS and the scripted acceptance round. We expect 0.4.4 in early January, but the release gate decides, not the date.

## Still open in 0.4.3 (19)

If a check of yours falls in one of these, confirm the pass another way (`show` commands on the lab, or a second check that must fail) before you rely on it.

- **Pings (3).** A ping without `source` can leave from the management address, so it can succeed or fail for the wrong reason. A ping that must fail can pass when the target address belongs to no lab node, for example after renumbering. *Workaround:* give every ping a `source` on a lab interface, and check the target address exists.
- **`link_down` and `node_isolated` (5).** Netdryrun doesn't yet wait for every session the fault ends: tunnels (including tunnels in a bridge or away from the fault), cEOS SVIs, bonds and Port-Channels, unnumbered sessions behind a far-end bridge on a non-FRR router, and links that carry only OSPF, IS-IS or static routes. A check can be read before the fault has had any effect. *These checks move out of 0.4.4 and return in 0.4.5 with proof that the fault was seen.*
- **Timing (3).** The Arista EOS neighbor `out-delay` isn't read, so the settle and hold windows don't stretch for it. On RouterOS, a short leak can be skipped while a stale-path window is open. `bgp_session state: down` can pass on a session that is only resetting.
- **Route reads (3).** NX-OS: `route present` reads the RIB, not the FIB, so a route that never reaches forwarding passes. A route check for a prefix inside the management subnet is met by the management interface's connected route. cEOS with IPv6 routing off when the baseline was recorded gets no guard against a `::/0` default.
- **Prefix counts and families (2).** `bgp_prefixes` on IPv4/IPv6 unicast doesn't count VPN routes imported into the default VRF, or EVPN type-5 routes there. NX-OS reads only the unicast summaries, so a session's EVPN or VPN family isn't seen.
- **FRR config load (1).** A `write memory` during the run can rewrite `frr.conf` and hide a line the router rejected.
- **BGP roles (1).** A `role` on a VRF session is accepted while a `bgp confederation` line sits in the default `router bgp` block.
- **NX-OS FHRP (1).** HSRP or VRRP configured after boot isn't seen, so a ping from a node that holds a virtual address can be misread.

## Fixed for 0.4.4, not released yet (18)

- **Prefix counts:** add-path paths counted as prefixes on Junos and NX-OS; graceful-restart stale paths counted on SR Linux, EOS, Junos and NX-OS.
- **Routes:** the node's own exported prefix on SR Linux and Junos (RT-0048); NX-OS aggregates behind a static route and floating statics that lost selection; an imported EVPN path marked best beside the CE path on SR Linux; Docker's default route chosen over the lab's.
- **Families:** Junos EVPN and VPN tables mapped to no family, so their sessions were skipped.
- **Timing and the convergence gate:** a route that takes one advertisement interval per hop; the interval read before the gate; an extra node dropped from the gate when its first read failed; a node with prefix counts still moving at the gate's limit let through with a warning; VRF sessions on drivers that can't list VRFs.
- **Others:** a ping with no lab address of the target's family returning over management; an FRR `network` line with extra spaces never checked; BGP role shapes no capture backs; docs that said the gate waits for every session when it waits only in the default VRF.

Each code fix comes with a test that fails on the 0.4.3 code and passes with the fix.

## What changes in 0.4.4

0.4.4 ships with a published list of which checks it can judge on which OS and for which fault. Outside that list a check refuses to give a verdict (exit `2`) instead of passing. Inside it there is no known false pass at the tag.

Think you can make it say "passed" when it shouldn't? [Open a corpus case](https://github.com/netdryrun/Netdryrun/issues/new?template=corpus-case.yml) and it becomes a permanent must-fail test.
