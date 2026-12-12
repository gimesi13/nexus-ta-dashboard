**3 new Communication failures, all in tests reworked by NXS-14302**

_Likely cause: NXS-14302 (gergely.gimesi) reworked the Communication AutoTest steps/helpers and directly touches all 3 failing CommunicationWorkflow tests; not infra._

- 2× assertion (Hermes batchIds; counts[ERROR]==1 got 0), 1× 400 "contents must not be null"

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9833938)
