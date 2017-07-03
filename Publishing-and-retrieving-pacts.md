## Publishing

Pacts are published by making a `PUT` request to the path `/pacts/provider/PROVIDER/consumer/CONSUMER/version/CONSUMER_VERSION_NUMBER` with the pact json document as the body. 

For example:
```
curl -v -XPUT \-H "Content-Type: application/json" \
-d@spec/pacts/a_consumer-a_provider.json \
http://your-pact-broker/pacts/provider/A%20Provider/consumer/A%20Consumer/version/1.0.0
```

You most likely won't need to get your hands dirty with curl however, as pact publishing is built in to most of the native pact libraries already. See the [Language support](https://docs.pact.io/documentation/sharings_pacts.html#language-support) section of the documentation on "Sharing Pacts" on docs.pact.io to find out how to configure pact publishing in your language.

Note that the consumer application version is expected to be in semantic version format, unless you have [configured it otherwise](https://github.com/pact-foundation/pact_broker/wiki/Configuration#version-parser).

## Retrieving

### Latest pact for a provider and consumer

Note that the "latest" pact is determined by inspecting the consumer version number of the pact according to semantic versioning rules, not by the timestamp.

```
http://your-pact-broker/pacts/provider/PROVIDER_NAME/consumer/CONSUMER_NAME/latest
```

The `latest` endpoint returns the latest pact, regardless of tags. If you want to [use tagging][using-tags] to enable you to effectively make "feature branch pacts", then you should verify the `latest-untagged` instead of the `latest`.

```
http://your-pact-broker/pacts/provider/PROVIDER_NAME/consumer/CONSUMER_NAME/latest-untagged
```

To retrieve the latest pact for a given tag, use:

```
http://your-pact-broker/pacts/provider/PROVIDER_NAME/consumer/CONSUMER_NAME/latest/TAG
```

### Latest pacts for a provider

```
http://your-pact-broker/pacts/provider/PROVIDER_NAME/latest
```

### All latest pacts

```
http://your-pact-broker/pacts/latest
```

Use the built in HAL Browser at `/hal-browser/browser.html` to explore more endpoints in the pact broker.

[pact_broker-client]: https://github.com/bethesque/pact_broker-client
[versionomy]: https://github.com/dazuma/versionomy
[using-tags]: https://github.com/pact-foundation/pact_broker/wiki/Using-tags
