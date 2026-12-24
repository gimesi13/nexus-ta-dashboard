**9 continuing QuotaGroup scheduling failures (Project is readonly) — 0 new fails**

_Likely cause: test/data — all 9 are pre-existing 409 "Project is readonly!" on test project 118880140, not infra or a product regression._

- 9× QuotaGroup scheduling → 409 "Project is readonly!", all continuing, 0 new

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9982458)
