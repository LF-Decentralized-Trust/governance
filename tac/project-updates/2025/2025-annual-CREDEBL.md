[//]: # (SPDX-License-Identifier: CC-BY-4.0)

# 2025 Annual Review CREDEBL

**Approved by the LF Decentralized Trust TAC:** 2025-06-26 ([record](../../meeting-minutes/2025/2025-06-26.md))

## Project Health

LF Decentralized Trust CREDEBL [LFX Insights Dashboard](https://insights.lfx.linuxfoundation.org/foundation/lf-decentralized-trust/reports/contributors?project=credebl&bestPractice=false&dateFilters=Last%20Year&dateRange=2024-01-01%20to%202024-12-31&compare=PP&granularity=month&hideBots=true&repository=all)

This project is a new project so the contribution activity is not as high as other projects. However, We have already seen some new contributors started exploring and the PRs are getting through.

## Maintainer Diversity

- Currently all the maintainers are from AYANWORKS and as we have already started receiving the contributions from the community, once we get Major PRs we will start adding more maintainers.
- The MAINTAINERS.md file is up to date and can be found [here](https://github.com/credebl/.github/blob/main/MAINTAINERS.md)

## Project Adoption

Several Government Entities and Enterprise companies are using the CREDEBL project for production use cases.

The following entities are using the project:
- https://www.bhutanndi.com - Bhutan NDI for Royal Government of Bhutan.
- https://www.ict.gov.pg/sevis-wallet - SevisPass Digital ID Pilot for Papua New Guinea.
- https://sovio.id - Sovio SaaS

## Goals

### Performance Against Prior Goals

The current project roadmap is public and can be found here: [CREDEBL Roadmap](https://github.com/orgs/credebl/projects/14)

During the last month, the project has achieved the following goals:
- The weekly community calls have been setup to have all roadmap and development discussions in the open community.
- The project TSC has been formed. Regular meetings will be setup soon.
- After moving into LFDT, team has made a major release [v2.0](https://github.com/credebl/platform/releases/tag/v2.0.0) of the project
- We delivered an introductory session in OpenWallet Foundation in [Wallet Interop SIG](https://lf-openwallet-foundation.atlassian.net/wiki/spaces/GROUP/pages/130187265/2025-04-07+Wallet+Interop+SIG)
- We are participating in the LFX mentorship with following programs:
  - [LFDT - Test coverage and improved documentation for CREDEBL Platform project](https://mentorship.lfx.linuxfoundation.org/project/92df3acf-9c1e-4a27-b9a4-cb5ed4293435)
  - [LFDT - Evaluate use of Unikernals for scaling controller & mediator instances in CREDEBL deployments](https://mentorship.lfx.linuxfoundation.org/project/d501d6f7-b964-44f5-a079-1b20adc4f06a) 

### Next Year's Goals

The project has the following goals for the next year:
- Scaling for Mediator & Agents
  - Improve Session management in Credo & Mediator
  - External KMS
  - Message pick-up Repository, Socket Dock
- OpenID4VC 
  - Issuance & Presentation specs
  - SD-JWT, JWT-VC, mDL formats
- Revocation using W3C Status List (BitString)
- Trust Registry Service (ToIP)
- Hedera & Cheqd ledger support
- Cloud Wallet (for holders)
- Wallet Utilities
  - Export wallet from shared agent -> import into a dedicated agent
  - Import X509 based cert/key

### Help Required

LF Decentralized Trust can help with the following:
- Promote the CREDEBL project within the LF Decentralized Trust community
- Help with the workshops and Mentorship Program

## Project Lifecycle Status Recommendation

The CREDEBL is already used in production with large scale deployments at a national level. However, based on the suggestions from TAC, we will focus on increasing the maintainer diversity through LFDT events such as webinars, workshops. Until then, the project can remain in the incubation.
