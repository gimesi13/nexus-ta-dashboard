**No new failures — 3 continuing Communication test failures (2 assertions, 1 payload 400).**

_Likely cause: test/data — no code changes or infra timeouts in the window._

- 2× assertion "Condition not satisfied" + 1× 400 "contents must not be null", all in Communication

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9834882)
