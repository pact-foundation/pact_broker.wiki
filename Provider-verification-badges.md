_Note that badges are disabled by default for security reasons. See the [Badges](https://github.com/pact-foundation/pact_broker/wiki/Configuration#badges) section of the Configuration page for more information._

If you are publishing [[Provider verification results]] to your Pact Broker, you can also display the verification status in your README using a badge. Your badge will look better than the example one shown below, as it will be an SVG, and this example one is a PNG because Github wikie/svg/content type didn't play nicely together.

[![Pact Status](https://cdn.rawgit.com/wiki/pact-foundation/pact_broker/images/foo-bar-badge-verified.svg)](https://test.pact.dius.com.au)

```
[![Pact Status](https://test.pact.dius.com.au/pacts/provider/Bar/consumer/Foo/latest/badge.svg)](https://test.pact.dius.com.au)
```