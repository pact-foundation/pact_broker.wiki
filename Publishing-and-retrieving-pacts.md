## Publishing

If you have a Ruby project, use the [pact_broker-client][pact_broker-client] gem.

If you don't, then you can use a curl request to PUT the pact to the right location.

```
curl -v -XPUT \-H "Content-Type: application/json" \
-d@spec/pacts/a_consumer-a_provider.json \
http://your-pact-broker/pacts/provider/A%20Provider/consumer/A%20Consumer/version/1.0.0
```

## Retrieving

Use the URL:

```
http://your-pact-broker/pacts/provider/A%20Provider/consumer/A%20Consumer/latest
```

[pact_broker-client]: https://github.com/bethesque/pact_broker-client