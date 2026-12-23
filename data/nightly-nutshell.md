**9 continuing QuotaGroup scheduling failures — all 409 'Project is readonly!', no new fails**

_Likely cause: test-data/state — QuotaGroupScheduling tests get 409 'Project is readonly!' on project 118880140; no new fails and no code changes in the window._

- 9× QuotaGroupScheduling — 409 CONFLICT 'Project is readonly!' (test project locked)

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9983368)
