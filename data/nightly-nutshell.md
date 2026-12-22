**5 new failures in Tracker and QuotaGroup, all backend HTTP 500s from QA services, with no code changes in the window.**

_Likely cause: QA backend 500s (bosapi quoting + feasibility-data-store); no test or QA-deploy commits in the window to blame._

- Tracker (3): initializationError — bosapi-qa quoting returns HTTP 500 at setup
- QuotaGroup (2): calculateAdhoc 500 from feasibility-data-store (AsyncError calculatePrice)

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9982799)
