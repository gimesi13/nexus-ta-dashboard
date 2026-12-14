**3 continuing Communication failures — no new failures, no infra timeouts**

_Likely cause: continuing test/data failures (Spock assertions + one 400 bad-request); no code changes or infra timeouts in the window._

- 2× Spock assertion 'Condition not satisfied' (Communication) — not infra

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) · [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9835195)
