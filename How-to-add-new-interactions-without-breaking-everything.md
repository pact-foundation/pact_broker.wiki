In summary: keep the CI running against a stable version of the pact, while simultaneously providing a new version for the provider team so they can update their code and provider states. Once both the stable and the new versions of the pact are green, the new version can be published as the stable version.

_Remember:_ just because you're doing consumer driven contracts doesn't meant that the consumer team gets to tell the provider team what to do. Please remember that the best results will be achieved by a collaborative approach between the two teams. Communicate with your nice human words folks.

TODO: need to add tagging to Pact Broker Client!!!!

## Approach 1 - use latest-untagged

1. Configure the provider to verify the `latest-untagged` pact version instead of the `latest` eg `http://pact-broker/pacts/provider/Animal%20Service/consumer/Zoo%20App/latest-untagged`
1. Publish the updated pact version with a tag eg. `feat-a`
1. Send the URL of the new feature pact to the provider team (eg. `http://pact-broker/pacts/provider/Animal%20Service/consumer/Zoo%20App/latest/feat-a`) and let them know to update their provider states.
1. Once the feature and the master pact versions are both passing, then publish the feature pact without a tag.

