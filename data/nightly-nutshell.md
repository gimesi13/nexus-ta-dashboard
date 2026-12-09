**4 continuing failures from AWS SNS 500s on the quotaGroups backend - no new failures tonight.**

_Likely cause: infra - AWS SNS returning 500 on the quotaGroups backend (dk-project-quota-group-rest), continuing from prior runs, not a code or test regression._

- 4x SNS 500 on quotaGroups (Segment x3, Survey x1) - all continuing, 0 new

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9761799)
