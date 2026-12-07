**No new failures — the 9 stable Communication/Project failures look like test-harness/assertion issues, not infra or a code change.**

_Likely cause: Test-side — Communication tests send an encoded JSON object as the path segment (400 'Suspicious Path Character'/empty-body 400); no commits in window and no infra signatures._

- 7× Communication: encoded JSON object sent as path segment → 400 'Suspicious Path Character'/empty-body 400 (test-harness)

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9742798)
