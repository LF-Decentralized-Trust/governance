# Project Health

**Approved by the LF Decentralized Trust TAC:** 2026-02-12 ([record](../../meeting-minutes/2026/2026-02-12.md))

CREDEBL Team is actively working on upgrading the current platform to support new standards such as OpenId4VC adding new credential formats such as ISO mDoc, SD-JWT, and DC API Support.

The [active contributors](https://insights.linuxfoundation.org/project/credebl/contributors?timeRange=previousQuarter&start=2025-10-01&end=2025-12-31&widget=active-contributors) are decreased in this quarter. Majority of the contributors are from AYANWORKS team. We are  working with LFDT staff to increase the outreach to built a more diverse community of contributors.

The Technical Steering Committee (TSC) is currently not actively meeting. We are planning to revive the TSC and from this quarter and we plan to schedule regular meetings. We will make the related public announcement in the community soon.

# Questions/Issues for the TAC
There are no questions/issues.

# Releases
- Release [2.1.1](https://github.com/credebl/platform/releases/tag/v2.1.1) on 15-Oct-2025
- Release [2.1.2](https://github.com/credebl/platform/releases/tag/v2.1.2) on 23-Oct-2025
- Release [2.1.3](https://github.com/credebl/platform/releases/tag/v2.1.3) on 13-Nov-2025

# Overall Activity in the Past Quarter
Following key features are built during the last quarter:
- Enhanced user management with support for Single Sign-on (SSO)
- Improved session management
- Enhanced notification module to support multiple email providers e.g. Resend, AWS SES, and SMTP. Removed dependency on SendGrid.
- OpenId4VC/VP Implementation with support for SD-JWT, ISO mDoc & DC-API
- Bump of versions of core dependencies
- Several quality of life improvements & bug fixes
- Support for Bun.js runtime

# Current Plans
- Upgrade agent-controller to support latest version of credo-ts (v0.6.1)
- Release OpenId4VC/VP implementation with support for SD-JWT, ISO mDoc & DC-API
- Extensibility support for Platform's NestJS micro-services and API Gateway, to allow developers inject their own business logic before/after a micro-service is invoked.
- Increase the outreach to build a more diverse community of contributors.

# Maintainer Diversity
Maintained primarily by AYANWORKS team.

# Contributor Diversity
Contributors are primarily from AYANWORKS team, however, we are actively working with LFDT staff to increase the outreach to built a more diverse community of contributors.

# Additional Information
None.