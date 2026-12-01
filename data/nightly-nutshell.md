**12 new failures — mainly Communication, Tracker**

_Likely cause: Possibly NXS-14300 by gergely.gimesi — touches Tracker (3 overlapping new fails)._

- 7× other — contents must not be empty
- 5× assertion Condition not satisfied — contents must not be empty

⚠️ Contract drift: 3 new response-schema violation(s) vs baseline.
- PATCH /u1/nexus/projects/{}/endlinkSecurity 500 :: Response status 500 not defined for path '/u1/nexus/projects/{projectId}/endlinkSecurity'.

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9724398)
