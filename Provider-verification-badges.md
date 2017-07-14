_Note that badges are disabled by default for security reasons. See the [Badges](https://github.com/pact-foundation/pact_broker/wiki/Configuration#badges) section of the Configuration page for more information._

If you are publishing [[Provider verification results]] to your Pact Broker (v2.3.0+), you can also display the verification status in your READMEs using a shiny badge like this one:

[![Pact Status](https://cdn.rawgit.com/wiki/pact-foundation/pact_broker/images/foo-bar-badge-verified.svg)](https://test.pact.dius.com.au)

The URL of the badge is the URL of the latest pact with `/badge.svg` appended, and it works for the `/latest/TAG` and `/latest-untagged` pact URLs as well 

* Latest pact badge: `https://your-broker/pacts/provider/PROVIDER/consumer/CONSUMER/latest/badge.svg`
* Latest tagged pact badge: `https://your-broker/pacts/provider/PROVIDER/consumer/CONSUMER/latest/TAG/badge.svg`
* Latest un-tagged pact badge: `https://your-broker/pacts/provider/PROVIDER/consumer/CONSUMER/latest-untagged/badge.svg`)

The markdown to include in your README is as follows:

```markdown
[![Foo/Bar Pact Status](https://your-broker/pacts/provider/PROVIDER/consumer/CONSUMER/latest/badge.svg)](https://your-broker)
```

For example:

```markdown
[![Foo/Bar Pact Status](https://test.pact.dius.com.au/pacts/provider/Bar/consumer/Foo/latest/badge.svg)](https://test.pact.dius.com.au)
```

## Options

[![Pact Status](https://cdn.rawgit.com/wiki/pact-foundation/pact_broker/images/long-badge.svg)](https://test.pact.dius.com.au)

If your consumer and provider name make your badge too long to be aesthetically pleasing, you can shorten it in the following ways.

* Show just the consumer or provider name by adding `?label=consumer` or `?label=provider` to the end of the URL.

 [![Pact Status](https://cdn.rawgit.com/wiki/pact-foundation/pact_broker/images/consumer-badge.svg)](https://test.pact.dius.com.au)

* Use the pacticipant's initials by adding `?initials=true`

 [![Pact Status](https://cdn.rawgit.com/wiki/pact-foundation/pact_broker/images/initials-badge.svg)](https://test.pact.dius.com.au)

* Use both the `label` and the `initials` params to show only the initials of the consumer or provider.


