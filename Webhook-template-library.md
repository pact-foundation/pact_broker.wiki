Please feel free add any that you think might be useful to others.

# Bamboo

```json
{
  "request": {
    "method": "POST",
    "url": "http://master.ci.my.domain:8085/rest/api/latest/queue/SOME-PROJECT?os_authType=basic",
    "username": "username",
    "password": "password",
    "headers": {
      "Accept": "application/json"
    }
  }
}
```

# Slack

```
{
  "request": {
    "method": "POST",
    "url": "https://hooks.slack.com/services/<webhook id>",
    "body": {
      "channel": "#<your-channel-here>", 
      "username": "webhookbot", 
      "text": "New version of pact created for <Consumer>/<Provider>: ${pactbroker.pactUrl}", 
      "icon_emoji": ":ghost:"
    }
  }
}
```