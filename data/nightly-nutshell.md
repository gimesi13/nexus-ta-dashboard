**3 continuing BOS project-accept failures from a QA backend 500 — no new failures this run**

_Likely cause: QA backend 500 on project accept (HTTP 403 in the dk-project-crm call chain) — not a code regression._

- 3× BOS project accept — QA 500 INTERNAL_SERVER_ERROR, not a literal 502; 0 new failures

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9994230)
