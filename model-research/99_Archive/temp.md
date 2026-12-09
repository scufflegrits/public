# Multicast Service Reflection Support Review

**Review date:** 2026-11-01

## Finding

Cisco IOS XE documents Multicast Service Reflection (MSR), the `ip service
reflect` command, and the Vif interface. Cisco lists the base feature in IOS XE
3.4S. Cisco lists Unicast-to-Multicast Destination Translation and Splitting
as introduced in IOS XE Cupertino 17.9.1a. That 17.9.1a release is the
introduction point for this enhanced operation; it is not the introduction
point for all MSR functionality.

Evidence now distinguishes feature support from licensing and runtime
validation:

- Cisco release notes document MSR enhancements at the ISR 4000 and Catalyst
  8300 family level. This covers the ISR4431/K9 and both C8300 models at the
  product-family/release-note level. No exact-PID test on the selected later
  releases (ISR4431: 17.12.8; C8300: 17.15.6) was found.
- Cisco's current 8000 Series Secure Routers license matrix explicitly lists
  MSR under **Routing Advantage** in the OS Essentials/Routing Advantage
  feature set. The Cisco 8000 Secure Router licensing guide includes
  C8375-E-G2 in the Large platform class. This documents C8375-E-G2's MSR
  entitlement, though an exact C8375 configuration test at the selected IOS XE
  release was not found.
- Cisco's Catalyst 8000 troubleshooting article says Network Advantage is
  required for its MSR example, but that lab uses a Catalyst 8500. Catalyst
  8300 models have a Network Advantage network-stack option; confirm the exact
  entitlement and behavior for the deployed PID and software. This source does
  not establish an ISR4431 license requirement.
- Cisco's configuration examples use autonomous IOS XE CLI. The sources
  reviewed do not say that Autonomous mode is a strict feature requirement,
  nor do they document MSR support in controller/SD-WAN mode. Treat controller
  mode as unverified.

## Platform findings

| Router | Finding |
| --- | --- |
| `ISR4431/K9` | **Supported at ISR 4000 family/release-note level.** |
| `C8300-1N1S-4T2X` | **Supported at Catalyst 8300 family/release-note level.** |
| `C8300-1N1S-6T` | **Supported at Catalyst 8300 family/release-note level.** |
| `C8375-E-G2` | **MSR entitlement documented; exact runtime validation remains incomplete.** |

## Operating mode and software notes

The general IOS XE configuration workflow uses router CLI, multicast
routing, PIM, a Vif interface, and `ip service reflect`. Cisco's product
license matrix distinguishes the secure-router OS feature set (CLI/Web UI)
from SD-WAN subscriptions, and places MSR under Routing Advantage. However,
the sources reviewed do not explicitly state that MSR is restricted to
Autonomous mode or unavailable in SD-WAN/controller mode. Do not present that
restriction as confirmed.

IOS XE Cupertino 17.9.1a is the documented introduction point for
unicast-to-multicast destination reflection and splitting on the named ISR
4000 and Catalyst 8300 families. It is reasonable to treat 17.9.1a as the
minimum for that enhanced operation on those families; it does not by itself
prove every mode or exact PID/release combination. The C8375-E-G2's secure
router-specific software/release support must be checked separately.

## Corrections to the earlier draft

- The earlier blanket **Supported** status for all four models overstated the
  C8375-E-G2 runtime evidence. Its Routing Advantage MSR entitlement is now
  documented, but exact configuration validation at the selected release is
  still absent.
- The Catalyst 8000 troubleshooting article uses a Catalyst 8500 on IOS XE
  17.9.4. Its title alone does not prove every Catalyst 8000 model supports
  MSR. It does directly state a Network Advantage requirement for that lab.
- The Network Advantage statement should not be generalized to ISR4431. For
  the two Catalyst 8300 models it is a strong family-level licensing
  indication, but check the deployed SKU and license state.
- The feature-parity statement for the C8375-E-G2 is not the basis for its
  entitlement finding; the Cisco secure-router licensing feature matrix is.
- The 17.9 community release-update blog is not platform support evidence.
  The product-family release notes and Cisco feature/license matrices are the
  relevant sources.

## Cisco sources

- [IP Multicast Configuration Guide, Cisco IOS XE 17.x — Implementing Multicast Service Reflection](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/ip-multicast/ip-multicast/m_imc_service_reflect-0.html) — feature behavior, configuration, restrictions, and feature information table.
- [Release Notes for Cisco 4000 Series ISRs, IOS XE Cupertino 17.9.x](https://www.cisco.com/c/en/us/td/docs/routers/access/4400/release/xe-17-9/isr4k-rel-notes-xe-17-9.html) — Cisco 4431 belongs to the series; 17.9.1a feature entry.
- [Release Notes for Cisco Catalyst 8200 and Catalyst 8300 Series Edge Platforms, IOS XE Cupertino 17.9.x](https://www.cisco.com/c/en/us/td/docs/routers/cloud_edge/c8300/rel_notes/17_9_x/cat8200-and-8300-rel-notes-xe-17-9-x.html) — Catalyst 8300 family and 17.9.1a feature entry.
- [Cisco 8000 Series Secure Routers WAN and Routing License Feature Matrices](https://www.cisco.com/c/m/en_us/products/software/wan-routing-licensing-feature-matrix.html) — MSR is listed under Routing Advantage for the OS Essentials/Routing Advantage feature set.
- [Cisco 8000 Series Secure Routers Licensing](https://www.cisco.com/c/en/us/td/docs/routers/cloud_edge/licensing/8000-series-secure-routers-licensing.html) — platform classes and C8375-E-G2 Large-class licensing.
- [Configure and Troubleshoot Multicast Service Reflection on Catalyst 8000](https://www.cisco.com/c/en/us/support/docs/ip/protocol-independent-multicast-sparse-mode-pim-sm/221125-configure-and-troubleshoot-multicast-ser.html) — Catalyst 8500 lab using IOS XE 17.9.4; Network Advantage requirement stated for the example.
- [Cisco Feature Navigator](https://cfnng.cisco.com/) — Cisco's recommended way to confirm exact platform and software image support.
