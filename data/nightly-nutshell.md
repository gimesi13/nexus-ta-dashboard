**3 new failures in BOS**

_Likely cause: No build changes — likely test/data or environment flakiness._

- 3× other — java.lang.RuntimeException:Project accept failed [sourceProjectId=<id>] [salesOrderGuid=abad79b4-4a6d-ef11-94b

⚠️ Contract drift: 3 new response-schema violation(s) vs baseline.
- PATCH /u1/nexus/projects/{}/endlinkSecurity 500 :: Response status 500 not defined for path '/u1/nexus/projects/{projectId}/endlinkSecurity'.

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9993675)
