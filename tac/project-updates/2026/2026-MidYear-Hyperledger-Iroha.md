[//]: # (SPDX-License-Identifier: CC-BY-4.0)

# 2026 Mid-Year Review of Hyperledger Iroha

This review covers progress since the 2026 annual review through August 13,
2026. Hyperledger Iroha remains an active Graduated project. The reporting
period included the Minamoto mainnet launch, live central-bank adoption,
continued Taira testnet hardening, and substantial work on consensus,
deterministic execution, SDKs, privacy, and operator tooling for Iroha 3.

## Project Health

Graduated status remains appropriate. The project delivered public-network
milestones, continued sustained engineering activity, expanded the maintainer
roster, and kept its public roadmap and implementation status current.

Hyperledger Iroha 3 powers the Minamoto mainnet. Four central banks used
Iroha 3 in the first half of 2026, including the Central Bank of Solomon
Islands (CBSI). CBSI moved from an Iroha 2 proof of concept to an Iroha 3
pilot for [Bokolo Cash](https://bokolo.soramitsu.io/).

The project has moved from proving the architecture to expanding an operational
platform. Current roadmap work builds on capabilities that are already deployed
and focuses on further performance, resilience, operator experience,
integration coverage, and broadly consumable release packaging. Contribution
activity remains concentrated in one organization and is the clearest area for
community-health improvement.

## Progress Against 2026 Goals

### Platform direction: Hyperledger Iroha 3 is the current generation

The annual review included a goal of continuing the Iroha 2 GA path. The
project's direction has since consolidated around Iroha 3 as the current and
future Hyperledger Iroha platform. Iroha 2 is not in active use and will not be
promoted as part of the project's 2026 goals.

Engineering, documentation, SDK, operator, and adoption work is now centered on
Iroha 3 / SORA Nexus. This includes asset and query APIs, offline-wallet flows,
transaction-fee handling, ISO 20022 payment messages, privacy, and integration
surfaces for regulated-finance deployments.

### Taira hardening and Hyperledger Iroha 3 mainnet rollout: Strong progress

The [Taira public testnet](https://medium.com/sora-xor/sora-taira-testnet-be8cfc924b58),
announced on March 3, 2026, is the integration and pre-production hardening
environment for SORA Nexus. Since the annual review, the project has continued
to improve multi-validator deployment profiles, signed rollout canaries,
routing and topology checks, restart handling, telemetry, and operator
runbooks.

On April 26, 2026, SORA launched the
[Minamoto mainnet](https://sora-xor.medium.com/sora-nexus-minamoto-mainnet-launch-5ef2819a5deb),
powered by Hyperledger Iroha 3. Minamoto introduced a public, value-bearing
environment with a burn-backed XOR claim path, while Taira remains available
for testing and changes that need to fail safely. This achieved the annual
goal of beginning the Iroha 3 / SORA Nexus mainnet rollout. Routine hardening,
capacity growth, and operational-evidence collection continue as usage expands.

### SORA Nexus data spaces and lanes

The project advanced work on data space manifests, policy boundaries and
atomic transactions across data spaces. Each data space can have multiple
lanes for routing and certifying transactions. Work on lanes covered dynamic
creation and retirement, routing, and evidence of data availability.

The core model is in use across Taira, Minamoto, and private data spaces. The
public [roadmap](https://github.com/hyperledger-iroha/iroha/blob/optimizations/roadmap.md)
tracks further topology refinements, multi-validator evidence, and release
closeout work as the network expands.

### Security, runtime validation, and end-to-end integration: Substantial progress

Work continued on Sumeragi v2 consensus and recovery, Kura durability, mandatory
data availability and reliable broadcast, canonical network identity, IVM ABI
and gas-policy enforcement, deterministic Norito wire formats, privacy proofs,
and cross-SDK conformance. The project also expanded fail-closed validation and
restart testing across consensus, Torii, wallets, and deployment tooling.

The current [implementation status](https://github.com/hyperledger-iroha/iroha/blob/optimizations/status.md)
records the extensive completed work as well as continuing validation. Current
priorities build on the functioning stack: completing the latest consensus
ownership and recovery integration, expanding deterministic multi-peer
validation, collecting security-release evidence, and regenerating release
artifacts from a clean source candidate.

### Community visibility and adoption: Strong progress; diversity remains a focus

Taira, Minamoto, public explorers, and the refreshed
[Iroha 3 documentation portal](https://docs.iroha.tech/) have made the current
platform more accessible to operators and builders. The documentation now
provides quickstarts, SDK entry points, architecture and reference material,
operator guidance, and multilingual navigation.

CBSI's original [Bokolo Cash proof of concept](https://soramitsu.co.jp/bokolo-cash)
ran on a permissioned Hyperledger Iroha 2 network. CBSI leads the 2026 pilot,
which it built with SORAMITSU in a private SORA Nexus data space powered by
Hyperledger Iroha 3.
[Three other central-bank projects](https://medium.com/sora-xor/sora-nexus-e32cfd1edef6)
also used the platform in the first half of 2026. Multiple companies are building
additional Iroha 3 / SORA Nexus projects, with releases planned for Q3 2026.

**October 2026 update.** The Bank of Papua New Guinea (BPNG) and SORAMITSU
also use Hyperledger Iroha 3 for their latest [Digital Kina](https://kina.soramitsu.io/)
work, including a trial of offline payments in Sogeri.

To turn this adoption into a broader user and contributor community, the
project plans to devote more effort in the second half of 2026 to recurring
online workshops and in-person educational meetups. These sessions will
introduce the Iroha 3 / SORA Nexus architecture, teach developers and operators
how to use the platform and its SDKs, provide hands-on guidance for building
and running projects, and explain how newcomers can contribute code, tests,
documentation, examples, and reviews.

Maintainer diversity improved, but contribution activity became more
concentrated during the reporting window. The detailed figures are recorded
below.

## Deliverables and Outputs (Past Six Months)

| Deliverable | Outcome |
|---|---|
| Taira public-testnet hardening | Continued rollout validation, recovery, routing, telemetry, and operator hardening for the public Iroha 3 / SORA Nexus integration environment. |
| Minamoto mainnet | Public SORA Nexus mainnet deployment powered by Iroha 3, with a value-bearing XOR migration path and public Torii and explorer surfaces. |
| Central-bank adoption | Four central banks used Iroha 3 in the first half of 2026, including CBSI for its Bokolo Cash pilot. |
| Ecosystem builder pipeline | Multiple companies began building projects on Iroha 3 / SORA Nexus, with releases planned for Q3 2026. |
| Sumeragi and Kura hardening | Continued multilane consensus, finality, durable recovery, restart safety, queue ownership, and storage-ordering work, including mandatory Kura persistence before state commit, formal recovery models, four-peer Byzantine soak testing, and memory/backpressure guards. |
| SORA Nexus data spaces and lanes | Work on data space policies and manifests, atomic transactions across data spaces, lane routing and data availability. |
| IVM, Kotodama, Musubi, and Norito | Further first-release ABI enforcement, deterministic execution and gas controls, contract/toolchain work, canonical serialization, and cross-platform artifact checks. |
| Privacy and regulated-finance flows | Advances in zero-knowledge and confidential-transfer paths, offline cash and wallet protocols, fee handling, ISO 20022 integration, and cross-chain settlement proofs. |
| SoraFS V1 | Delivered deterministic reputation scoring, canonical schemas, proofs, governance and orderbook flows, Torii and CLI surfaces, and JavaScript/Python SDK helpers; rollout work continues on production ingest and publishing. |
| SDK and mobile delivery | Continued Kotlin, Java, Swift, JavaScript, Python, Rust, and C# alignment with Iroha 3, mobile/offline-wallet interoperability work, and reproducible native-artifact workflows. |
| Documentation and operations | A refreshed, multilingual Iroha 3 portal with Taira and Minamoto examples, plus expanded deployment checks, runbooks, and release-provenance tooling. |

## Goals for the Second Half of 2026

- Build on the operational Iroha 3 foundation by completing the latest
  Sumeragi v2 integration and release-closeout work, expanding crash/restart
  and deterministic four-validator validation, and regenerating ABI,
  wire-format, OpenAPI, and release-provenance artifacts from a clean source
  candidate.
- Continue operating Taira as the pre-production proving ground and expand
  Minamoto operations with signed canaries, multi-validator topology evidence,
  recovery rehearsals, observability, and operator documentation.
- Establish Iroha 3 as the sole current product line across releases, SDKs,
  documentation, examples, operator guidance, and adopter onboarding.
- Complete the mapping of lanes to data spaces and validate routing, data
  availability, privacy, and atomic transactions across data spaces end to end.
- Improve developer experience through stable SDK packages, cross-SDK fixture
  tests, reproducible mobile artifacts, examples, and a more predictable public
  release-note cadence.
- Support the planned Q3 launches from companies building on Iroha 3 / SORA
  Nexus and turn those launches into reusable examples for future adopters.
- Recruit and mentor contributors from additional organizations, grow repeat
  reviewers into maintainers, and publish a current `ADOPTERS.md` containing
  only adopters that have approved public attribution.
- Establish a regular programme of online workshops and in-person educational
  meetups that teaches developers and operators how to use Iroha 3 / SORA
  Nexus, build and run projects, and contribute code, tests, documentation,
  examples, and reviews.

## Help Required

There are no immediate blockers requiring TAC intervention. LF Decentralized
Trust (LFDT) can help in three areas.

- **Release readiness.** Minamoto demonstrated that Iroha 3 could run a
  public network. As of August 13, we had yet to publish a tagged Iroha 3
  node release for independent operators. Which checks do other LFDT projects
  use to confirm that operators can reproduce a build, verify signed artifacts,
  and recover a node after a crash? Example release checklists would help.
- **Independent security review.** We would welcome introductions to reviewers
  who can assess consensus recovery and privacy protections for offline
  payments.
- **Contributor outreach.** Please help us promote Taira and Minamoto
  workshops and connect with academic groups and developers interested in
  privacy, interoperability, and central bank digital currencies.

We did not see the [2026 LFDT Mentorship Program call for proposals](https://www.lfdecentralizedtrust.org/blog/the-2026-lfdt-mentorship-program-is-officially-open)
in time to submit a project. We're sorry we missed the opportunity. We'll
monitor LFDT announcements for the 2027 call and share it with Iroha
maintainers as soon as it opens.

## Maintainer and Contributor Diversity

The [2026 annual review](https://lf-decentralized-trust.github.io/governance/project-updates/2026/2026-annual-Hyperledger-Iroha/)
reported 19 maintainers, 18 of whom used Soramitsu email addresses. The current
[maintainer roster](https://github.com/hyperledger-iroha/iroha/blob/main/MAINTAINERS.md)
lists 21 maintainers: 18 with Soramitsu addresses and 3 without them. The
entries for Emiliano and Nikita landed on the main-branch
roster during this reporting period, so the number of non-Soramitsu maintainers
increased from one to three.

For the [180 days ending August 13, 2026](https://insights.linuxfoundation.org/project/iroha/contributors?timeRange=past180days&start=2026-02-14&end=2026-08-13),
LFX Insights recorded 10 active contributors from 3 organizations, down from
15 contributors and 5 organizations in the preceding period. Two contributors
accounted for 74% of activity. LFX attributed 98% of activity to Soramitsu.

Soramitsu's investment in central bank projects helps explain its large share
of activity. The LFX figures alone cannot explain the drop in participation.
One possibility is that the shift to Iroha 3 made it harder for occasional
contributors to find a starting point. In
[Q4 2025](https://lf-decentralized-trust.github.io/governance/project-updates/2025/2025-Q4-Hyperledger-Iroha/),
outside contributors added a CLI command and a transfer test. This period,
much of the work required familiarity with consensus recovery or wallet
integration. When an organization has just one contributor, a break in that
person's activity affects both counts.

Our workshops will highlight small, self-contained contributions such as SDK
examples and integration tests that new contributors can take on with help
from a maintainer.

## Useful Links

- [Hyperledger Iroha repository](https://github.com/hyperledger-iroha/iroha)
- [Public roadmap](https://github.com/hyperledger-iroha/iroha/blob/optimizations/roadmap.md)
- [Implementation status](https://github.com/hyperledger-iroha/iroha/blob/optimizations/status.md)
- [Documentation portal](https://docs.iroha.tech/)
- [Published GitHub releases](https://github.com/hyperledger-iroha/iroha/releases)
- [Iroha 3 node release criteria](https://github.com/hyperledger-iroha/iroha/blob/optimizations/specs/first_release_completion_goals.md)
- [Build Iroha 3 from source](https://docs.iroha.tech/get-started/install-iroha.html)
- [Iroha Connect browser SDK and widget for Minamoto (November 2026)](https://github.com/hyperledger-iroha/iroha/releases/tag/connect-browser-v0.0.3-minamoto.1)
- [Bokolo Cash](https://bokolo.soramitsu.io/)
- [Taira explorer](https://taira-explorer.sora.org/)
- [Minamoto explorer on SoraMetrics](https://sorametrics.org/minamoto)
- [LFDT mailing list](https://lists.lfdecentralizedtrust.org/g/iroha)
- [Telegram community chat](https://t.me/hyperledgeriroha)
- [Discord](https://discord.com/channels/905194001349627914/905205848547155968)
