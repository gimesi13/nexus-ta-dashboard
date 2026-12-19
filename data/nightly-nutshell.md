**9 continuing QuotaGroup scheduling failures — test project 118880140 is read-only; no new fails.**

_Likely cause: QuotaGroup scheduling tests hit 409 "Project is readonly!" on test project 118880140 — test data/environment, not infra or a code change._

- 9× QuotaGroup scheduling — 409 "Project is readonly!" on project 118880140

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9963365)
