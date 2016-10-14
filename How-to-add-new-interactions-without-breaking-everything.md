Keep the CI running against a stable version of the pact, while simultaneously providing a new version for the provider team so they can update their provider states. Once both the stable and the new versions of the pact are green, the new version can be published as the stable version.

TODO: need to add tagging to Pact Broker Client!!!!

1. Configure your CI to tag the pact that it publishes with a known name. eg. `master`
1. Configure the provider to verify the master pact eg `http://pact-broker/pacts/provider/Animal%20Service/consumer/Zoo%20App/latest/master`
1. Publish the updated pact version with a different tag eg. `wip`
1. Send the URL of the WIP pact to the provider team (eg. `http://pact-broker/pacts/provider/Animal%20Service/consumer/Zoo%20App/latest/wip`) and let them know to update their provider states.
1. Once the wip and the master pact versions are both passing, then publish the wip pact to the master tag.