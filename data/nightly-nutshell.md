**1 new failure in AudienceGroup — a rename-to-special-character assertion timed out (test/timing, no code changes)**

_Likely cause: test/data or timing flakiness — a Spock waitFor(5) rename check timed out; no code or QA-deploy changes in the window._

- 1 new AudienceGroup rename waitFor(5) timeout; the other 9 fails are the ongoing QuotaGroup "Project is readonly!" 409s, unchanged from prior.

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9984081)
