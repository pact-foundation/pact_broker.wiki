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

Available in version 1.18.0.beta.1 and later.

## Protect all resources including diagnostics

```ruby
PactBroker::App.new do | config |
  config.protect_with_basic_auth :all, {username: 'username', password: 'password'}
end
```

## Protect application resources, excluding diagnostics

```ruby
PactBroker::App.new do | config |
  config.protect_with_basic_auth :app, {username: 'username', password: 'password'}
end
```

## Protect only write requests

```ruby
PactBroker::App.new do | config |
  config.protect_with_basic_auth :app_write, {username: 'username', password: 'password'}  
end
```

## Protect all application resources, with separate readonly account

```ruby
PactBroker::App.new do | config |
  config.protect_with_basic_auth :app_read, {username: 'username', password: 'password'}  
  config.protect_with_basic_auth :app, {username: 'anotherusername', password: 'anotherpassword'}  
end
```

## Use multiple accounts

```ruby
PactBroker::App.new do | config |
  config.protect_with_basic_auth :app, {username: 'username', password: 'password'}  
  config.protect_with_basic_auth :app, {username: 'anotherusername', password: 'anotherpassword'}  
end
```
