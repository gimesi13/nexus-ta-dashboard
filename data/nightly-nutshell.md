**3 new BOS failures — QA backend returning 500 on project accept**

_Likely cause: QA backend 500 on project accept (internal HTTP 403 in the DKMS call chain); no code changes in the window to blame._

- 3× BOS "Project accept failed" — QA /accept HTTP 500 (INTERNAL_SERVER_ERROR), internal HTTP 403 PUT in the DKMS call chain

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9993675)
