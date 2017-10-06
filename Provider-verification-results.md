# Publishing

When a pact is verified against a provider, the outcome of that verification (pass or fail) needs to be made available to the consumer and provider teams, so they know whether or not the code in either project can be safely deployed. The pact verification tool can automatically publish the verification results back to the broker, and they will be displayed on the index page next to the pact details.

To use the verifications feature, you will need version 2.0+ of the Pact Broker, and a Pact implementation that wraps version >= 1.11.1 of the pact gem, or pact-jvm >= 3.5.4.

Note that you can only publish verification results for pacts that were retrieved from a pact broker. You cannot publish results for local pact files.

## Configuration

The exact method of configuration will depend on the implementation you are using, but the principle remains the same. You will need to set the provider application version, and turn the `publish_verification_results` setting on. Please check the documentation for your pact verification tool for instructions on how to configure verification publishing.

The recommended way to do this so that you only publish verifications from your CI is to detect some environment variable that is only available during CI (eg. `BUILD_NUMBER`).

```ruby
#assuming BUILD_NUMBER is only available in your CI
build_number = ENV.fetch('BUILD_NUMBER','dev') 
publish_flag = !!ENV['BUILD_NUMBER']

Pact.service_provider "My Service Provider" do
  app_version "1.3.#{build_number}"
  publish_verification_results publish_flag
end

```

If your pact URL includes basic auth configurations for the pact broker, these will be used to publish the verification.

# Querying

Once your verification is published, your consumer build will need some way of determining the verification results before releasing to production.

To do this, you need to know the version number of your candidate release eg. `1.2.3`. To get the verification results, use the URL `/verification-results/consumer/{consumer}/version/{consumerApplicationVersion}/latest`

The response will look like this:
```json
{
  "success": false,
  "providerSummary": {
    "successful": [
      "Animals"
    ],
    "failed": [
      "Wiffles"
    ],
    "unknown": [
      "Bar"
    ]
  },
  "_embedded": {
    "verificationResults": [
      {
        "providerName": "Animals",
        "providerApplicationVersion": "2.0.366",
        "success": true,
        "verificationDate": "2017-10-04T08:00:00+08:00",
        "_links": {
          "self": {
            "title": "Verification result",
            "name": "Verification result 1 for Pact between Zoo App (v1.2.102) and Animals",
            "href": "http://pact-broker/pacts/provider/Animals/consumer/Zoo%20App/pact-version/912ed8e37fd6d9ebf19275baaf9d38811542749d/verification-results/1"
          },
          "pb:pact-version": {
            "title": "Pact",
            "name": "Pact between Zoo App (v1.2.102) and Animals",
            "href": "http://pact-broker/pacts/provider/Animals/consumer/Zoo%20App/version/1.2.102"
          }
        }
      },
      {
        "providerName": "Wiffles",
        "providerApplicationVersion": "3.6.100",
        "success": false,
        "verificationDate": "2017-09-29T08:00:00+08:00",
        "_links": {
          "self": {
            "title": "Verification result",
            "name": "Verification result 1 for Pact between Zoo App (v1.2.102) and Wiffles",
            "href": "http://pact-broker/pacts/provider/Wiffles/consumer/Zoo%20App/pact-version/a9872a3080629cbcb40363552d1f677c00be45c3/verification-results/1"
          },
          "pb:pact-version": {
            "title": "Pact",
            "name": "Pact between Zoo App (v1.2.102) and Wiffles",
            "href": "http://pact-broker/pacts/provider/Wiffles/consumer/Zoo%20App/version/1.2.102"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://pact-broker/verification-results/consumer/Zoo%20App/version/1.2.102/latest",
      "title": "Latest verification results for consumer Zoo App version 1.2.102"
    }
  }
}
```
