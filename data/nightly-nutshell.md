**9 new QuotaGroup failures — 8 blocked by a read-only test project, 1 delivery-mode assertion.**

_Likely cause: test/data — 8 scheduling tests hit a 409 "Project is readonly!" on project 118880143 (read-only fixture, not infra); no QA deploy maps to these endpoints._

- 8× QuotaGroup scheduling tests — 409 "Project is readonly!" on project 118880143
- 1× QuotaGroupDelivery assertion — deliveryMode STANDARD, expected ACCELERATED

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9939641)
