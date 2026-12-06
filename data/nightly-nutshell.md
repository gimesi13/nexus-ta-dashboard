**9 continuing failures and 0 new — test-side request encoding and validation expectations, no infra or product changes.**

_Likely cause: test-side — communicationId sent as a JSON object in the request path (400 Suspicious Path Character / empty body) and a Project NotFound-vs-validation expectation mismatch; no infra or product changes._

- 7× Communication — communicationId sent as JSON {..} in the path → 400 Suspicious Path Character / empty body

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9738888)
