**12 new failures: 9 Communication (backend 400 'contents must not be empty') plus 3 Tracker propagation test assertions.**

_Likely cause: mixed — Communication backend regression from CommunicationRest QA deploy NXS-13845 (david.nagy); Tracker is test/data in gergely.gimesi's new propagation tests (NXS-14300 / NXS-13727)._

- 9× Communication → POST /projects/communications HTTP 400 "contents must not be empty/null" (backend NXS-13845, david.nagy) — not infra
- 3× Tracker → Spock assertions incl. 409 "Project is readonly!" in new propagation tests (NXS-14300 / NXS-13727)

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9724398)
