**3 continuing BOS sample-creation failures — QA project-accept 500s, no new failures**

_Likely cause: QA environment/backend — project-accept returns 500 (DkmsError, internal HTTP 403 PUT); no code changes in the window._

- 3× BOS sample-creation fail on project-accept 500; all continuing from the prior run, none new.

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9994176)
