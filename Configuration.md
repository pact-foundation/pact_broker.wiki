# Default configuration values

Change them to your desired values in the `config.ru`

```ruby
app = PactBroker::App.new do | config |
  config.log_dir = File.expand_path("./log")
  config.auto_migrate_db = true
  config.use_hal_browser = true
  config.validate_database_connection_config = true
  config.enable_diagnostic_endpoints = true
  config.use_case_sensitive_resource_names = true
  config.html_pact_renderer = default_html_pact_render
  config.version_parser = PactBroker::Versions::ParseSemanticVersion
end
```

# Version parser

Configure `version_parser` with a lambda or an object/class that responds to call. It should accept a string, and return a sortable object if the version is valid, and nil if the version is not valid.

```ruby
class MyCustomVersionParser
  def self.call string_version
    ....
  end
end

PactBroker::App.new do | config |
  config.version_parser = MyCustomVersionParser
end
```

If you want to customise the error messages to indicate what sort of version format is expected, create a yml file with the following:

```yml
en:
  pact_broker:
    errors:
      validation:
        consumer_version_number_header_invalid: "Custom message"
        consumer_version_number_invalid: "Custom message"
```

```ruby
# In config.ru, after configuring the Pact Broker app
I18n.config.load_path << "./path/to/your/custom/messages/file.yml"
```

# Using basic auth

Example:

```ruby
PactBroker::App.new do | config |
  config.protect_with_basic_auth :app_read, {username: 'username', password: 'password'}
  config.protect_with_basic_auth :app, {username: 'anotherusername', password: 'anotherpassword'}  
end
```

One or more scopes can be protected with the same username and password (use an array of scopes), and different scopes can be configured with different passwords.

The pre-configured scopes for basic auth are:

* `app_read` - protects GET requests. Use this in conjunction with `app` if you want a separate readonly account.
* `app_write` - protect only PUT, POST, DELETE requests.
* `app` - protect all requests to the application (but not the diagnostic endpoints).
* `diagnostic` - protect the diagnostic resources.
* `all` - protect all app and diagnostic resources for all request methods.
