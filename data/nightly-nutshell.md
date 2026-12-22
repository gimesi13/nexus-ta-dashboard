**5 new failures — mainly Tracker, QuotaGroup**

_Likely cause: No build changes — likely test/data or environment flakiness._

- 5× other — [AsyncError{runnableName='calculatePrice', exception=com.surveysampling.api.exceptions.FeignResponseException:

⚠️ Contract drift: 4 new response-schema violation(s) vs baseline.
- PATCH /u1/nexus/projects/{}/endlinkSecurity 500 :: Response status 500 not defined for path '/u1/nexus/projects/{projectId}/endlinkSecurity'.

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9982799)
