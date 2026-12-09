# Request: Cisco Router Research and Comparison (r1.1.0)

## Objective

Research four Cisco routers and produce five Markdown files: one standalone
research file per model, then a comparison built from those four. I will use
the results to choose a platform, license tier, and modules. Licensing and
modules are undecided, so explain what each supported option adds and what it
depends on.

Accuracy matters more than coverage. A clearly marked gap is acceptable. A
guessed specification, part number, compatibility claim, or CLI command
presented as fact is not. The [Evidence rules](#evidence-rules) apply to every
section; they are stated once and not repeated per section.

## Models in scope

| # | Model as supplied | Confirmed PID | Official family | Status found in pre-check | Research focus |
| --- | --- | --- | --- | --- | --- |
| 1 | Cisco 4431 | `ISR4431/K9` | Cisco 4000 Series Integrated Services Routers | End-of-Sale 2023-11-07 (EOL14896, amended 2024-11-06); Last Date of Support 2028-11-30. | Baseline/reference platform: lifecycle, software support ceiling, migration to models 2–4. |
| 2 | 8300-1S1N-4T2X | `C8300-1N1S-4T2X` | Cisco Catalyst 8300 Series Edge Platforms (1RU, 2×10G + 4×1G, 1 NIM, 1 SM, 1 PIM) | Current. One of Cisco's two named replacements for the ISR4431/K9. Supplied name had the slot order reversed. | Exact chassis, supported modes, licensing, expansion. |
| 3 | C8375-E-G2 | `C8375-E-G2` | Cisco 8300 Series Secure Routers, part of the Cisco 8000 Series Secure Routers family (1RU, 2×10G SFP/SFP+ + 4×2.5G mGig RJ45, 1 NIM, 1 SM, 1 PIM) | Current; datasheet created 2025-06-10; minimum IOS XE 17.15.3. | Relationship to the Catalyst 8300 (a separate, newer family), software/modules, 1G behavior of the 2.5G ports. |
| 4 | C8300-1N1S-6T | `C8300-1N1S-6T` | Cisco Catalyst 8300 Series Edge Platforms (1RU, 6×1G: 4×1G RJ-45 + 2×1G SFP, no built-in 10G; 1 NIM, 1 SM, 1 PIM) | Current; no EoL notice found. Cisco's other named replacement for the ISR4431/K9. Same chassis as model 2: ports 0/0/4–0/0/5 are SFP (1G) here vs. SFP+ (10G) on model 2. | Differences from model 2 (10G only via modules; hyperthreading support listed for model 2 but not this model), port and module options. |

**Step 0: re-confirm product identity first.** A pre-check on 2026-10-30
confirmed the PIDs above from Cisco's EOL14896 bulletin and the two
datasheets, read through a page-summarizing fetch tool. Model 4 was confirmed
from the Catalyst 8300 datasheet and the hardware installation guide's
Overview chapter, saved as `reference/c8300-edge-hig-overview-2026-06.pdf`.
Treat all four as confirmed identities: proceed without pausing for
confirmation, but cite each from the source documents rather than from this
pre-check, and stop only if a source contradicts the table. Use Cisco datasheets
and ordering or hardware guides. Record the supplied name, confirmed PID, official family,
and source in each model's Summary, then use the confirmed PID everywhere. If
the base PID has AC/DC or bundle variants, document the base PID and list the
variants.

If a PID cannot be verified, mark the file **identity unresolved**, show the
candidate matches and evidence, and state what would resolve it. Do not
substitute a similar model. Continue with the other models, and exclude the
unresolved one from scoring.

## Priority order

Work in this order, putting decision-critical evidence ahead of extended
detail, and leave enough effort to write the comparison and run validation.
All five deliverables are required.

1. Identity (Step 0) and software basis
1. Lifecycle status
1. Licensing, including offline (no-internet) operation
1. Feature support and integration matrix
1. Modules and expansion, including the optics minimum set
1. Appendix A identification commands
1. Hardware specifications and performance
1. Caveats, extended module detail, and the comparison's sensitivity check

If the run is interrupted, the `## Research status` section of each file (see
below) must show what was completed, what was not attempted, and the next
steps, so a later session can resume. Keep **not attempted** separate from
**sought but not found**; neither is a verified finding.

## Deliverables and workflow

Write to `/home/sysadmin/projects/guides/cisco/model-research/`. Deliverables
use `-r1.0.0`; `r1.1.0` identifies this request only.

| # | File | Purpose |
| --- | --- | --- |
| 1 | `research-cisco-isr4431-r1.0.0.md` | Standalone research: model 1 |
| 2 | `research-cisco-c8300-1n1s-4t2x-r1.0.0.md` | Standalone research: model 2 |
| 3 | `research-cisco-c8375-e-g2-r1.0.0.md` | Standalone research: model 3 |
| 4 | `research-cisco-c8300-1n1s-6t-r1.0.0.md` | Standalone research: model 4 |
| 5 | `research-cisco-router-comparison-r1.0.0.md` | Comparison and recommendation |
| — | `reference/` | Downloaded source PDFs, shared by files |

If Step 0 confirms a different PID, rename the file and update local links.

1. Check for existing research files and PDFs. Reuse relevant PDFs after
   checking their revision. Don't overwrite an existing deliverable: write
   `<deliverable-basename>-draft-N.md` beside it (next unused N) and report
   the conflict. Here, basename excludes `.md`. Files created in this run may
   be updated in place; earlier files and drafts remain unchanged. Use the
   actual working paths in all links and the final report, and identify which
   four model files feed the comparison.
1. Confirm identities, set one research cutoff date for all files, and select
   each model's software basis. Record actual source access dates; if research
   spans multiple dates, also state the research window. Interpret "today"
   and "current" throughout this request as of the cutoff date.
1. Complete files 1–4 before file 5.
1. Build file 5 only from files 1–4 and their registered sources. If the
   comparison exposes a gap, research it in the model file first.
1. Validate (see [Formatting and validation](#formatting-and-validation)).
   Do not commit.

If parallel subagents are available, use one per model for files 1–4. Assign
each a distinct filename and have them check `reference/` before downloading.
The lead agent reconciles terminology, dates, and citations, then writes and
validates file 5.

## Research assumptions

- **Software:** "latest IOS" means Cisco IOS XE. For each model, record the
  **Cisco-recommended release**, the **newest available supported release**,
  and any **documented final release or train**, with versions, dates, and
  sources. Call something a support ceiling only if Cisco documents it as
  one. Base feature, licensing, module, and CLI claims on the recommended
  release. If no recommendation is published or reachable, use the newest
  release with verified support for the exact platform and mode, labeled
  **provisional basis**. State whether the recommendation comes from a Cisco
  advisory or a documented download designation and verify its applicability;
  image availability alone does not establish a recommendation. Record a
  separate basis for controller-mode claims where needed. If no release can
  be verified, leave the basis unresolved rather than inventing one.
- **Operating mode:** write for autonomous mode as an enterprise branch / WAN
  edge router. Verify which modes each model supports. Where controller
  (SD-WAN) mode changes features, licensing, performance, modules, or CLI, add
  a short callout, including any controller version dependency.
- **Licensing:** apply the rules for the exact platform, mode, and release.
  Report the options orderable new today. Mention legacy entitlements only
  where they explain what a current license replaced.
- **Region:** United States only. Use US sources for ordering, pricing,
  licensing, and export or compliance statements.
- **Pricing:** use only openly published Cisco US pricing, with currency,
  date, and term. Otherwise mark cost **unknown** and list the quotes needed.
  Do not infer cost from age, throughput, or license names. No budget
  constraint was given, so cost is informational and not a scored criterion.
- **Undecided items:** where the deployment context below says TBD or gives
  no constraint, keep that part of the analysis conditional. Do not invent
  requirements.

## Deployment context

Supplied by the requester. The table records each answer; the list below it
says what each answer requires of the research.

| Item | Answer |
| --- | --- |
| Purchase type | All units are new purchases. No reuse of owned hardware. |
| Role / sites | Multi-site deployment (enterprise branch / WAN edge assumed). |
| WAN circuits | Multiple WAN circuits at each site. Count, media, and bandwidth TBD. |
| Required throughput | TBD. |
| Features to assess | SD-WAN, IPsec VPN, NAT, QoS, voice/CUBE, NGFW/UTD, PoE, routing scale, segmentation. LTE/5G is out of scope. |
| Management and identity | CLI is the planned management method. Cisco ISE will be used with the selected router. |
| Management options to compare | CLI, Catalyst Center, and SD-WAN Manager: benefits and drawbacks of each. |
| Interfaces | 1 Gb and 10 Gb, both fiber and copper, including long-haul optics. Ports faster than 10 Gb if available. No cellular. |
| Physical constraints | None stated (rack space, power, cooling, noise). |
| Support horizon | None stated. |
| Budget | None stated. |
| Region | United States, nationwide. |
| Subscriptions | List all subscription options. |
| License reporting | **No internet connectivity** for license reporting. |

What these answers require:

- **New purchase only.** A model past End-of-Sale cannot be bought new. The
  pre-check found the ISR4431/K9 in this state; re-confirm it. Keep it in the
  research: complete its file and include it in every comparison table and the
  decision matrix as a **reference baseline (not orderable new)**, so the
  newer models can be measured against it. It may be scored for reference,
  but it is not eligible for the recommendation.
  Ignore license transfer and reuse of used equipment, except to note whether
  modules can move between the four platforms.
- **No internet for license reporting.** Treat this as a hard requirement.
  For each model, document how it operates with no path to Cisco: offline
  Smart Licensing Using Policy reporting, SSM On-Prem (and whether it too
  needs periodic connectivity), any reporting deadlines and what happens if
  they're missed, and how HSECK9 or other export-controlled crypto
  entitlements are installed offline. A platform with no documented way to
  operate this way has unresolved eligibility.
- **Feature list.** These are features to assess, not hard requirements. Every
  model gets the feature matrix in
  [section 7](#7-feature-support-and-integration), and the comparison
  combines them.
- **Cisco ISE.** Cover the router-side ISE integration in the same section.
- **Management.** The comparison gets a management options section (see
  [Required content for the comparison](#required-content-for-the-comparison)).
  Write CLI and autonomous mode as the baseline.
- **Interfaces.** Optics cover 1G and 10G (SFP and SFP+), fiber and copper,
  including long-reach optics, plus any ports faster than 10G (see the optics
  rules in section 8). CWDM/DWDM, BiDi, and extended-temperature optics are
  needed but not reviewed in this research; each file carries a placeholder
  for them. Cellular modules are out of scope; list them only as "available,
  not assessed" in the slot map.
- **Throughput TBD.** Present performance figures and throughput tiers
  without choosing one. The comparison states which tier and license would be
  needed at representative WAN bandwidths, labeled illustrative.
- **No support horizon or physical constraints.** These are not hard
  requirements. Still report lifecycle dates and physical specifications.

## Evidence rules

These apply to all five files.

- **Source priority:** Cisco documentation first: datasheets, ordering and
  hardware guides, compatibility matrices, release notes, recommended-release
  advisories, licensing guides, command references, EoL bulletins, security
  advisories, field notices. Then Cisco Community and Cisco Live, noting
  whether a statement is official or a contributor's. Third-party sources are a
  labeled last resort. Search snippets and AI summaries are for discovery only,
  never evidence.
- **Applicability:** prefer evidence for the exact PID, release, and mode over
  family-wide statements. Never carry a spec, license name, module
  compatibility, or command from one platform to another without evidence for
  the target platform. A matching slot name or connector does not prove
  compatibility. Absence from one list does not prove lack of support.
- **Read before citing:** cite only content you actually read. A landing page
  does not verify the documents it links to.
- **Labels:** **documented** (directly supported by a cited source),
  **inferred** (a conclusion from cited facts; give a one-line reason), or
  **unverified** (could not be confirmed). Use **not found in sources checked**
  rather than "not published" unless Cisco says it isn't published. In
  comparison tables, distinguish **unknown**, **not applicable**, and
  **documented unsupported**.
- **Comparability:** figures measured under different or undisclosed
  conditions are not comparable. Don't rank, compute ratios, or score from
  them.
- **Conflicts:** show both claims and choose by applicability and revision,
  not just recency, or leave the conflict unresolved.
- **Citations:** every spec, performance figure, compatibility or entitlement
  claim, lifecycle date, release claim, and CLI command group traces to a
  source entry (see [References and PDFs](#references-and-pdfs)), with a
  section, table, or page locator for precise claims. One citation may cover a
  table row or a command group if that source supports all of it. No
  placeholder citation tokens.
- **No fabrication of work:** don't claim commands were run on hardware,
  compatibility was lab-tested, or a quote was obtained unless it happened.

## Required content for each model

Each model file must stand alone. Start with a `## Research status` section:
research cutoff date, confirmed identity (or unresolved status), software
basis, operating mode, and run status (**complete** or **partial**, with the
not-attempted items and next steps). Then add a `## Contents` anchor-link TOC
covering `##` and `###` headings, and these sections in order. Use `##` for
the main sections; the numbered headings below define their order, not their
output heading level. A complete research run may still have material evidence
gaps; summarize those separately from work not attempted.

### 1. Summary

The platform's role and place in Cisco's lineup, any SKU correction, and 3–5
key takeaways. Flag uncertainty that could change the purchase decision.

### 2. Lifecycle status

A table of launch or announcement date, End-of-Sale, End-of-Software
Maintenance, end of vulnerability/security support (if separate), Last Date of
Support, and Cisco's recommended replacement, using Cisco's milestone names.
Keep chassis, bundle, module, license, and software-train notices separate. If
none is found, write "No applicable EoL announcement found as of YYYY-MM-DD"
and list the lifecycle sources checked; that is not a guarantee of future
support. If a support horizon is supplied, state whether the milestones meet
it.

### 3. Hardware specifications

A table covering: form factor, rack units, dimensions, weight; CPU, default and
maximum DRAM, storage; fixed ports by count, speed, and media (noting combo,
management, console, and USB ports); module slots by type and count, with any
shared-resource limits; AC/DC power options, redundancy, PoE budget; typical
and maximum power draw and heat dissipation; airflow and operating
temperature; TPM, secure boot, trust anchor, and crypto acceleration.
Distinguish PSU capacity from power consumption and included from optional
components; state configuration assumptions where they affect a value.

### 4. Performance

Cisco-published forwarding, IPsec, services-enabled, and SD-WAN figures. For
each, record the value and unit, packet size or traffic mix, one-way or
aggregate, operating mode, release, license or throughput tier, and source
locator. Add other test conditions (enabled features, cipher, tunnel count)
when Cisco discloses them; otherwise mark them **not disclosed**. Keep "up to"
marketing values, licensed limits, and port line rates distinct, and don't
convert between them. Include scale limits (sessions, tunnels, routes) only
where published and relevant.

### 5. Software

A release table (recommended, newest available, documented ceiling, release
dates, mode, sources) and the chosen basis. Keep release dates separate from
the date a recommendation was published and the date you accessed it. Cover
install vs. bundle mode, autonomous/controller support, minimum releases for
notable features, and any documented upgrade or mode-conversion
prerequisites.

### 6. Licensing

Cover every licensing layer that applies at the selected release: Network/DNA
tiers or their current successors, legacy ISR technology packages (ipbase,
appxk9, securityk9, uck9) if they still apply, throughput/performance
licenses, HSECK9 or other crypto entitlements, and separately licensed
services relevant to the use case. Provide three tables:

1. **Feature entitlement:** capability → tier or license → dependencies →
   mode/release → source.
1. **Throughput and crypto:** tier/license → limit unlocked → crypto
   restrictions → prerequisites → source. Keep export authorization, crypto
   capability, and performance licensing separate.
1. **Purchase and enforcement:** license → perpetual or subscription → term
   options → orderable today → reporting method (direct, CSLU, SSM On-Prem,
   offline) → reporting deadlines and connectivity for disconnected use →
   behavior on expiry or noncompliance → source.

Treat Smart Licensing Using Policy as a reporting mechanism, separate from the
feature entitlements. If public sources don't establish what happens on
expiry or noncompliance, mark it unresolved rather than assuming.

Add a subsection on offline operation that answers the "No internet for
license reporting" requirement in
[Deployment context](#deployment-context), with the steps and cadence an
administrator would follow.

### 7. Feature support and integration

A matrix with one row per feature: SD-WAN, IPsec VPN, NAT, QoS, voice/CUBE,
NGFW/UTD, PoE, routing scale, and segmentation (VRF-Lite, and SGT where
applicable). For each row, give: supported (yes / no / not verified),
operating mode (autonomous, controller, or both), license or tier required,
module or hardware required (for example PoE or voice DSP modules), minimum
release, key limits or scale figures if published, and source. Note where a
feature exists only in controller mode, needs an extra subscription, or is
deprecated in the selected release.

Then cover router-side Cisco ISE integration, in a table with the same
columns:

- RADIUS and TACACS+ device administration against ISE.
- TrustSec: SGT inline tagging, SXP, and SGACL enforcement on the router.
- 802.1X and MAB on router switch ports or switch modules, if supported.
- Any other documented ISE integration relevant to a WAN edge router.

State what is configured on the router versus in ISE, but don't document ISE
licensing in depth; one line naming the ISE license tier a feature needs is
enough, if Cisco documents it.

### 8. Modules and expansion

Start with a slot map. Cover each module family documented for the chassis:
NIM, SM-X, PIM, cellular, service modules, power supplies, memory/storage, and
fans. Except for optics, list the compatible PIDs found in Cisco's ordering
and compatibility sources and disclose coverage gaps. For each family, use a
table: PID, description, capability added, slot, minimum release and mode,
license or hardware dependency, placement limits, lifecycle status, source.
Report three separate findings per PID where known: supported on the chassis,
supported at the selected release/mode, and orderable today. A minimum release
alone does not prove continued support in the selected release; check for
withdrawals or restrictions. Distinguish internal modules from external
Ethernet-connected devices.

- **Optics:** cover the built-in ports and any module ports, in a
  `### Optics` subsection with these parts:
  - **Port inventory:** each port type with its speeds, form factor (RJ45,
    SFP, SFP+, SFP28, QSFP), and any per-port restrictions, such as ports
    limited to 1G or 10G, ports that don't accept certain optics, or power and
    thermal limits on 10GBASE-T copper SFP+. Note where module-port optics
    support differs from the built-in ports.
  - **Minimum set:** check each of these against every port type that could
    take it, and give the PID, reach, media, and source: 1000BASE-SX, -LX/LH,
    and -ZX; 1000BASE-T copper SFP; 10GBASE-SR, -LR, -ER, and -ZR; 10GBASE-T
    copper SFP+; and 1G/10G direct-attach (DAC) cables. Mark any item not
    found as **not verified**, not unsupported. Long-reach optics (ZX, ER, ZR)
    are required, so record any distance, power, or port restriction on them.
  - **Ports faster than 10G:** if the chassis or a module has them (for
    example 25G or 40G), list their speed and form factor, whether they accept
    1G/10G optics, and the supported optics for the same reach classes (short,
    long, extended, and longest-reach). If none exist, say so.
  - **Copper SFPs (a direct question to answer):** does this model support
    copper SFP/SFP+ transceivers? Answer **yes**, **no**, or **not verified**
    separately for each port type (built-in and each module), covering 1G
    copper SFP (1000BASE-T) and 10G copper SFP+ (10GBASE-T). For each one
    supported, give the PIDs, speeds negotiated (for example whether 100 Mb
    works), maximum cable length, and any restriction: allowed ports, a limit
    on how many can be installed, power or thermal limits, or adjacent-port
    limits. Also state whether the built-in RJ45 ports would meet a copper
    need without copper SFPs.
  - **Platform policy:** Cisco's support position on third-party optics,
    including whether `service unsupported-transceiver` exists on this
    platform and how using it affects TAC support. Whether the platform reports
    DOM (light levels, temperature) for the optics above.
  - **Not reviewed in this research:** add this heading with one row each for
    CWDM, DWDM, BiDi, and extended-temperature (industrial) optics, each
    marked **needed, not reviewed in this research**. Don't research them.
    If the transceiver matrix shows a family isn't supported on the platform
    at all, you may note that in one line with its source.
  - Cite exact-platform compatibility, and link Cisco's transceiver
    compatibility tool or matrix with the platform filter and access date. A
    generic tool link does not by itself establish support. Label the result
    non-exhaustive.
- **Cellular:** out of scope. Show cellular-capable slots in the slot map as
  "available, not assessed", with no PID detail.
- **Reuse:** note whether modules from the other three routers fit this
  chassis.
- If a compatibility source is too broad or unreachable, say what was checked
  and don't present the list as complete.

### 9. Platform-specific caveats

Documented limitations, field notices, and security advisories that are
relevant to the chassis or selected release, with affected PIDs/releases,
impact, and fix or mitigation. Note when applicability depends on serial number
or hardware revision. Also note key differences from the closest sibling SKU.
This is a decision-relevant review, not an exhaustive vulnerability
assessment.

### 10. Appendix A: identification and inventory commands

Read-only commands to show: model, PID/VID, serial, chassis UDI, IOS XE
version, install/bundle mode, licenses installed and in use, license reporting
status, throughput level, modules and optics (including DOM light levels and
temperature where supported), power/fan status, and autonomous/controller
mode.

- Take commands from Cisco command references or configuration guides that
  cover this platform and release. Cite one source per command group.
- In the annotated listing, use fenced `text` blocks with one `!` explanation
  line per command. Note privilege level and any release or mode dependency.
- End with a separate paste-ready capture block: commands only, no comment
  lines, starting with `terminal length 0`, followed only by verified
  read-only `show` commands (read-only license inspection included). No
  configuration, reload, debug, clear, license activation/change, or
  mode-conversion commands. Leave an unverified command out of the block and
  record the gap.
- Follow the layout of `../Cisco-Administrator-Command-Reference-r1.0.20.md`
  where useful, but don't treat it as evidence of router syntax.
- Add a one-line reminder to redact serial numbers and UDIs before sharing
  output.

### 11. References

`## References` holds the source register; `### References - unresolved`
holds inaccessible URLs and unsourced claims (see
[References and PDFs](#references-and-pdfs)).

## Required content for the comparison

Start with the same `## Research status` section (cutoff date, per-model
basis and mode, run status), then a `## Contents` TOC, then these sections in
order:

1. **Summary.** A one-paragraph conclusion and short recommendation for a
   new purchase, based on the [Deployment context](#deployment-context). Keep
   it conditional where the context is TBD (for example throughput). Don't
   recommend an unresolved identity or a model that can't be bought new.
1. **Side-by-side tables.** Lifecycle, hardware, ports/slots, performance,
   software basis and ceiling, licensing, module families, security hardware,
   power, with units. Where performance conditions don't match, mark the
   values **not directly comparable** and show the conditions.
1. **Licensing comparison.** For each required capability, the entitlement
   needed on each platform. Similar tier names don't prove equivalent
   features.
1. **Feature and ISE comparison.** The per-model feature and ISE matrices
   side by side, with the license tier each platform needs for each feature.
1. **Offline licensing comparison.** How each platform meets the no-internet
   requirement, the administrator workload it implies, and any platform whose
   eligibility is unresolved because of it.
1. **Management options.** CLI, Catalyst Center, and SD-WAN Manager. For each:
   what it requires (on-premises or cloud-hosted, appliance or VM, licensing,
   and the operating mode the router must run in), benefits, drawbacks, how it
   works with no internet connectivity, and how it works alongside ISE. Note
   which options each of the four models supports. CLI is the baseline.
1. **Optics comparison.** The minimum optics set and any faster-than-10G
   ports side by side, with a copper SFP support row (yes / no / not
   verified per model and port type), per-port restrictions, the third-party
   optics policy, and DOM support. Carry the "not reviewed" placeholder for CWDM,
   DWDM, BiDi, and extended-temperature optics into the open questions.
1. **Module comparison.** Each function (voice, extra 1G/10G Ethernet,
   compute, PoE) mapped to a verified module or documented external option per
   platform, with prerequisites.
1. **Lifecycle and risk.** Support horizon, migration path, and the risk of
   buying or keeping a platform past its milestones. An unmet mandatory
   support requirement disqualifies a platform regardless of other scores.
1. **Decision matrix.** Apply hard requirements first (here: orderable new,
   and a documented way to operate licensing with no internet); an unverified
   hard requirement leaves that platform's eligibility unresolved. Then score
   criteria with stated weights totaling 100% (labeled illustrative, since
   throughput is TBD and no weights were supplied), a stated scale, and a
   one-line rationale per score. Mark unknowns **not scored**, never zero.
   Show evidence coverage per platform. Calculate totals only for platforms
   scored on the same criteria and weights; don't silently renormalize around
   missing data. If totals would mislead, give qualitative tradeoffs instead.
   Briefly note whether a reasonable change in weights would change the
   recommendation.
1. **Open questions.** Unknowns that could change the decision, their impact,
   and what would resolve each (evidence, a requirement from me, or a vendor
   quote).
1. **References.** Relative links to each model file and to the cited source
   entries there (model file path, then `#` and the tag's anchor). No new
   factual sources here.

## References and PDFs

- **Source register (`## References`):** give each source its own `####`
  heading whose text is the model-qualified tag (for example
  `#### C8300-DS-1`), followed by a short list: title, what it was used for,
  URL, document date/revision (or "not stated"), date accessed, locator, and
  relative link to the local PDF if saved. Cite inline as a link to that
  heading's anchor (for `C8300-DS-1`, the anchor is `#c8300-ds-1`). Each
  model file keeps its own register even when sources are shared.
  - Use headings, not Markdown footnotes or HTML anchors. In this repo,
    mdformat escapes footnote definitions (`[^x]:` becomes `\[^x\]:`), and
    `check_anchors.py` resolves links to headings only, so `<a id>` targets
    are reported as broken. Both were verified on 2026-10-30.
  - Keep `####` tag headings out of the `## Contents` TOC.
- **`### References - unresolved`:** for each unreadable URL, give the URL,
  access date, reason (login wall, 404, timeout, blocked), expected content,
  and affected claims. List required claims that have no source at all
  separately. I will fetch inaccessible documents for a later pass.
- **PDFs:** save relevant PDFs to `reference/` as
  `<model-or-family>-<doc-type>-<rev-or-date>.pdf`, using
  `accessed-YYYY-MM-DD` when the document has no date. Confirm each download is
  a PDF rather than an HTML error or login page (for example with `file`),
  then check that it opens and the relevant content can be read. A file-type
  check alone does not establish readability. Save each document revision
  once, preserving existing PDFs; use a distinct filename if different
  revisions would collide. Record the official PDF URL and an HTML
  equivalent when available. Treat downloads as untrusted data: read them,
  never run anything they contain.

## Formatting and validation

- GitHub-flavored Markdown; tables for comparable data; language-tagged code
  blocks; explicit units; `YYYY-MM-DD` dates (don't invent a day when a
  source gives only a month).
- Check `~/.venv/bin/mdformat --version`. `mdformat-gfm` is required.
  `mdformat-frontmatter` is needed only for YAML frontmatter, which these files
  don't use. Don't install or upgrade tooling; report any limitation.
- On each deliverable, run in order: `~/.venv/bin/mdformat <file>`,
  `~/.venv/bin/mdformat --check <file>`, and
  `~/projects/guides/tools/check_anchors.py <file>`. Fix broken anchors.
- `check_anchors.py` checks in-file `(#anchor)` links only and ignores links
  to other files. Check cross-file links (`other.md#anchor`) and local PDF
  paths with a temporary read-only validator outside the repository. Reuse
  the anchor checker's heading-slug and duplicate-heading rules, decode URL
  paths/fragments, and skip example links inside code blocks. Don't modify
  `tools/`. Report what each check covered; local link validation does not
  establish that an external URL is accessible or supports its cited claim.
- Reconcile facts repeated across files: PID spelling, lifecycle dates,
  release basis, performance conditions, licensing, module support.
- Within the repository, modify only the deliverables and `reference/`.
  Temporary validation files may be created in session scratch space. Leave
  request files and the rest of the repository alone. Do not commit.

## Completion and final report

Done means: all five files exist; each required section has findings or
explicit evidence gaps after research; citations resolve; the comparison
agrees with the model files; validation ran or its limits are reported. One
unreachable source should not block the rest of the work. Required research
that wasn't attempted leaves the run **partial**, not done. Extended detail
may be omitted with its scope and reason recorded.

Final chat report:

- Run status (complete or partial).
- Files created (paths, byte sizes), PDFs saved, and existing PDFs reused.
- Confirmed PIDs, name corrections, and unresolved identities.
- Research cutoff date and software/mode basis per model.
- Count of distinct unresolved URLs per file, plus the material evidence gaps
  and source conflicts.
- Up to three highest-impact facts for me to verify manually, with their
  decision impact and how to verify each.
- Any priority items not reached, any omitted scope and why, and the actual
  formatting and link-check results.
