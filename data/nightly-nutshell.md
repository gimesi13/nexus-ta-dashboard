**3 new Communication failures from a QuotaGroupCommunicationCreateRequest.contents model/test mismatch — not infra, unattributed.**

_Likely cause: a model/test contract break (MissingPropertyException: no property `contents` on QuotaGroupCommunicationCreateRequest); not infra, and no deployed commit maps to Communication, so unattributed._

- 3× new Communication — MissingPropertyException: no property `contents` on QuotaGroupCommunicationCreateRequest (CommunicationHelper.groovy:56)

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9728424)
