_Note that badges are disabled by default for security reasons. See the [Badges](https://github.com/pact-foundation/pact_broker/wiki/Configuration#badges) section of the Configuration page for more information._

If you are publishing [[Provider verification results]] to your Pact Broker, you can also display the verification status in your READMEs using a shiny badge like this one:

[![Pact Status](https://cdn.rawgit.com/wiki/pact-foundation/pact_broker/images/foo-bar-badge-verified.svg)](https://test.pact.dius.com.au)

The URL of the badge is the URL of the latest pact with `/badge.svg` appended, and it works for the `/latest/TAG` and `/latest-untagged` PACT urls as well 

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




