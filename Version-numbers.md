When publishing a pact or a verification, the resource is associated with a particular version of the pacticipant (application), which is identified by a version number. Just to make it very clear - this version number that is specified in the URL of a pact or a verification is the _application version number_, not the pact version - pact versioning is done for you behind the scenes in the broker.

The format of the pacticipant version number should allow you to identify exactly which ref (sha) of the codebase was used to publish that pact or verification AND it should be a number that you can identify when you are about to release a version of your software so that you can use the `can-i-deploy` tool to ensure you are releasing with safety.

