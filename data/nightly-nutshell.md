**2 new failures (AudienceGroup, Quota) with no code changes — one QA infra timeout and one read-after-write convergence flake.**

_Likely cause: No code changes this window; a Quota async-wait timeout (QA 502, infra) and an AudienceGroup undelete read-after-write convergence flake (test/env)._

- AudienceGroup — undelete PUT succeeded but GET still reports isDeleted=true after 15s

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9964875)
