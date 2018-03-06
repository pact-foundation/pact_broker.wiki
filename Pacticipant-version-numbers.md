When publishing a pact or a verification, the resource is associated with a particular version of the pacticipant (application), which is identified by a version number. Just to make it very clear - this version number that is specified in the URL of a pact or a verification is the _application version number_, not the pact version - pact versioning is done for you behind the scenes in the broker.

The pacticipant version number should either _be_ the git sha (or equivalent for your repository), or a git tag name, or it should include the git sha or tag name as metadata if you are using semantic versioning eg. `1.2.456+405b31ec6`. 

A pacticipant version number should:

* identify the exact revision of the code base that published a pact or verification (so that you can use tags to identify and checkout the the `prod` version of your provider if you wish to test the "matrix".)
* exist only on one branch of your code (so that you don't end up tagging the same version as being on multiple branches)
* be known at release time (so you can pass it in to `can-i-deploy` to ensure that you are safe to release)

Good examples:

* cefbfb4d4e1a53b8044cf399fee21033e603e5fc
* a86579910
* 1.2.456+405b31ec6

Bad examples:

* 2.0.0 (despite the fact that this is used all over the docs)
* 1

## Pact Broker configuration

Note that there is an outstanding [bug](https://github.com/pact-foundation/pact_broker/issues/175) in relation to version number parsing, so please configure your broker to [order versions by date][order-versions-by-date]. By default, it expects semantic versions (which are now not recommended).

[order-versions-by-date]: https://github.com/pact-foundation/pact_broker/wiki/Configuration#ordering-versions-by-date