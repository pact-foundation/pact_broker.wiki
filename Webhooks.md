Webhooks allow you to trigger an HTTP request when a pact is changed, or a verification is published. The most common use case for webhooks is to trigger a provider build every time a pact changes, and to trigger a consumer build every time a verification is published. Used in conjunction with the [can-i-deploy][can-i-deploy] tool, this allows you to fully automate the CI/CD process for all the applications that use the Pact Broker, ensuring both sides of the contract are fulfilled before deploying.

The `can-i-deploy` tool mentioned above is a Pact Broker client CLI that allows you to easily check the status of the pacts for the application version you wish to deploy.

## Example CI/CD and webhook configuration

<img src="https://raw.githubusercontent.com/wiki/pact-foundation/pact_broker/images/webhook_end_to_end.png" width="600"/>

Note that if the pact content has not changed, it is "pre verified", and the provider verification portion of this diagram may be skipped.

<img src="https://raw.githubusercontent.com/wiki/pact-foundation/pact_broker/images/webhook_end_to_end_skip.png" width="600"/>

### Consumer CI
* `Consumer test & package job` - runs unit tests, runs pact tests, publishes pact. Triggers `Consumer pact check job`
* `Consumer pact check job` - checks the status of the pacts using `can-i-deploy`. If successful, triggers `Consumer deploy`. This job should fail if `can-i-deploy` returns false, to provide visibility of the status of your pacts in the build pipeline. Having this as a separate job rather than bundling it in with the test or deploy jobs means that the reason for a "failure" is obvious at a glance.
* `Consumer deploy job` - deploys consumer

### Provider CI
* `Provider pact verification job` - runs the pact tests, and publishes the verification results back to the broker.

### Pact Broker
* `contract_content_changed` webhook - triggers `Provider pact verification job`
* `provider_verification_published` webhook - triggers `Consumer pact check job`

# Related resources
* [[Webhook template library]] - a library of useful webhook templates
* [API documentation](https://github.com/pact-foundation/pact_broker/blob/master/lib/pact_broker/doc/views/webhooks.markdown) - note that there is not yet a UI for creating webhooks. If you're interested in creating one, contact us on the Pact Broker [gitter][gitter] channel.

[can-i-deploy]: https://github.com/pact-foundation/pact_broker-client#can-i-deploy
[gitter]: https://gitter.im/pact-foundation/pact_broker
