_Note that badges are disabled by default for security reasons. See the [Badges](https://github.com/pact-foundation/pact_broker/wiki/Configuration#badges) section of the Configuration page for more information._

If you are publishing [[Provider verification results]] to your Pact Broker, you can also display the verification status in your README using a badge.

The markdown to include in your README is as follows:

```markdown
[![Foo/Bar Pact Status](https://your-broker/pacts/provider/Bar/consumer/Foo/latest/badge.svg)](https://your-broker)
```

For example:

```markdown
[![Foo/Bar Pact Status](https://test.pact.dius.com.au/pacts/provider/Bar/consumer/Foo/latest/badge.svg)](https://test.pact.dius.com.au)
```


[![Pact Status](https://cdn.rawgit.com/wiki/pact-foundation/pact_broker/images/foo-bar-badge-verified.svg)](https://test.pact.dius.com.au)

