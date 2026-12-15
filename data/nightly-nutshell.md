**3 continuing Communication failures, no new fails — stable vs the prior night.**

_Likely cause: pre-existing Communication test/data drift (two Spock assertions + a 400 'contents must not be null'), not infra and not tonight's QA deploys._

- 2× Spock 'Condition not satisfied' + 1× 400 'contents must not be null' — all continuing, none new

[Full investigation](https://gimesi13.github.io/nexus-ta-dashboard/nightly.html) - [TeamCity](https://teamcity.dynata.com/buildConfiguration/Dk_Microservices_Gateways_NexusApi_RegressionTestQa_Nightly/9840861)
