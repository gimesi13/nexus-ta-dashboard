**9 continuing failures, no new — Communication tests send a malformed URL path and Project validation tests assert a stale message.**

_Likely cause: test/data — communicationId sent as a JSON object in the URL path (400 Suspicious Path Character); no build or QA-deploy changes, not infra._

- 7× Communication tests pass the communicationId as a JSON object in the URL path → 400 Suspicious Path Character / empty body

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9734758)
