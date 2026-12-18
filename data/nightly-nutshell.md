**9 new QuotaGroup scheduling failures — QA project 118880140 is readonly (409 CONFLICT), not infra**

_Likely cause: the shared QA project 118880140 is locked readonly, so every QuotaGroup scheduling write returns 409 CONFLICT — test-data/environment state, no product code or infra involved._

- 9× QuotaGroup scheduling — HTTP 409 CONFLICT "Project is readonly!" on project 118880140
- Not infra and no product code: the "QA 504" entry is actually a 409; NXS-14726 commits are test-module-only

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9962363)
