**9 continuing QuotaGroup scheduling failures — HTTP 409 'Project is readonly!', no new fails.**

_Likely cause: shared test project 118880140 is readonly, so schedule saves return 409 — a test-data/environment conflict, not infra or a code change._

- 9× QuotaGroup scheduling — 409 'Project is readonly!'; 0 new failures, all carried over from 3.0.2806

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9984967)
