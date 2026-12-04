**2 new failures in Project**

_Likely cause: VCS changes present but none map onto the failing packages — likely test/data, correlate manually._

- 2× NOT_FOUND / missing data — getProjectCore.projectId must be greater than or equal to 1

⚠️ Contract drift: 3 new response-schema violation(s) vs baseline.
- PATCH /u1/nexus/projects/{}/endlinkSecurity 500 :: Response status 500 not defined for path '/u1/nexus/projects/{projectId}/endlinkSecurity'.

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9734916)
