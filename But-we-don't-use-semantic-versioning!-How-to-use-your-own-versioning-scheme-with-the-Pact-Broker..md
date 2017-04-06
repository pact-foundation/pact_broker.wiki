In the `config.ru` file:

```ruby

class ParseVersion

  def self.call string_version
    # your code here
    # return an object that will correctly respond to <=> 
    # (the ruby order comparison operator)
    # return nil on error
  end

end

app = PactBroker::App.new do | config |
  config.version_parser = ParseVersion
end

```
