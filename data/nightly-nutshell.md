**9 continuing QuotaGroup scheduling failures — QA project is readonly (HTTP 409); no new failures and no code change implicated.**

_Likely cause: locked/stale QA test fixture (quotaGroup 118880140 returns 409 'Project is readonly!') — test/data, not infra and no commit implicated._

- 9× QuotaGroup — HTTP 409 'Project is readonly!'; all continuing, 0 new.

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9984512)
