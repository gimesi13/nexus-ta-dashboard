**2 new Project failures: invalid-project-ID notes test gets a 400 validation error instead of the expected NotFoundInDb**

_Likely cause: test/data — the invalid-project-ID notes test asserts a "NotFoundInDb" message but the API returns a 400 validation error; no committed change maps to Project._

- 2× Project "Get project notes with invalid project ID" (ids -1, 0): API returns 400 "projectId must be greater than or equal to 1", test expects "NotFoundInDb"

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9734916)
