# Example Python Consumer

![Build](https://github.com/pactflow/example-consumer-python/workflows/Build/badge.svg)

[![Can I deploy Status](https://testdemo.pactflow.io/pacticipants/pactflow-example-consumer-python/branches/master/latest-version/can-i-deploy/to-environment/production/badge.svg)](https://testdemo.pactflow.io/overview/provider/pactflow-example-consumer-python/consumer/pactflow-example-consumer-python)

[![Pact Status](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-python/consumer/pactflow-example-consumer-python/latest/badge.svg)](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-python/consumer/pactflow-example-consumer-python/latest) (latest pact)

[![Pact Status](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-python/consumer/pactflow-example-consumer-python/latest/master/badge.svg)](https://testdemo.pactflow.io/pacts/provider/pactflow-example-provider-python/consumer/pactflow-example-consumer-python/latest/master) (master/master pact) 

This is an example of a Python consumer using Pact to create a consumer driven contract, and sharing it via [PactFlow](https://pactflow.io).

Want to see what this example publishes? Browse the [read-only PactFlow demo workspace](https://testdemo.pactflow.io/login?code=88f7810e-c7dc-493b-9c3d-7849952f1d9a) (no sign-up needed) and look for the `pactflow-example-consumer-python` application. Our CI publishes this example's contracts and verification results there.

Want to run it yourself? Fork this repository and create a [free PactFlow trial account](https://pactflow.io/try-for-free/). Then create a read/write API token in your workspace settings, add it to your fork as the `PACTFLOW_TOKEN_FOR_CI_CD_WORKSHOP` GitHub Actions secret, and set `PACT_BROKER_BASE_URL` in `.github/workflows/build.yml` to your workspace URL (e.g. `https://<your-account>.pactflow.io`).

The project uses a Makefile to simulate a very simple build pipeline with two stages - test and deploy.

* Test
  * Run tests (including the pact tests that generate the contract)
  * Publish pacts, tagging the consumer version with the name of the current branch
  * Check if we are safe to deploy to prod (ie. has the pact content been successfully verified)
* Deploy (only from master)
  * Deploy app (just pretend for the purposes of this example!)
  * Tag the deployed consumer version as 'prod'

## Usage

See the [PactFlow CI/CD Workshop](https://github.com/pactflow/ci-cd-workshop).

To run the tests locally, run:

```
make test
```

To run the "fake ci" task:
```
export PACT_BROKER_BASE_URL="https://<your-account>.pactflow.io"
export PACT_BROKER_TOKEN="<your-read-write-api-token>"
make fake_ci
```
