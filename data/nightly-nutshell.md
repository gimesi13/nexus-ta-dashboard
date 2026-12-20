**9 continuing QuotaGroup scheduling failures - all HTTP 409 'Project is readonly!', no new fails and no code changes.**

_Likely cause: a locked/read-only test project (data/environment state), not infra or a code change - no commits or QA deploys in the window._

- 9x QuotaGroup scheduling tests - HTTP 409 'Project is readonly!' (all continuing; 0 new)

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9962094)
