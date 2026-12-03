**110 new failures, all one root cause: the shared test-data bootstrap could not generate project IDs, aborting every spec's setup**

_Likely cause: the shared test-data seeding step failed ("Could not find generated test project ids" in setupSpec) - a harness/data bootstrap break, not a product regression; no author blamed._

- All 110 new failures are the same `initializationError` in `TestDataLoader.loadTestCases`, thrown in `setupSpec` before any scenario ran
- Failures span every area uniformly and fixture-free specs still passed - no infra (timeouts/502/504) or assertion failures

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9728537)
