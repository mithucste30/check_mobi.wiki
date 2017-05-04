## 1. Place a call
```ruby
client = CheckMobi::Resources::Voice::Call.new(
           from: 'from_number',
           to: 'to_number',
           events: [], # array of events, default is [].
           notification_callback: 'http://valid_url',
           platform: 'web' # allowed values: ios, android, web, desktop
         )
```
**To add some actions to the call**

### a. Play Action
```ruby
play_action = CheckMobi::Resources::Voice::Actions::Play.new(
                 text: 'Any UTF-8 encoded text', # required
                 loop: 2, # => default 1
                 voice: 'MAN', # => default WOMAN, allowed values: WOMAN, MAN
                 language: 'en-AU', # => default is en-US
              )
client.events << play_action
```

### b. Send DTMF
```ruby
send_dtmf_action = CheckMobi::Resources::Voice::Actions::SendDTMF.new(
                       text: 'Any UTF-8 encoded text', # required
                       digits: '1W2',
                       async: false # => default is true
                   )
client.events << send_dtmf_action
```

### c. Wait Action
```ruby
wait_action = CheckMobi::Resources::Voice::Actions::Wait.new(
                       length: 2, # => default is 1
              )
client.events << wait_action
```

### d. Hangup Action
```ruby
hangup_action = CheckMobi::Resources::Voice::Actions::Hangup.new(
                       reason: 'rejected', # => allowed values: rejected, busy
              )
client.events << hangup_action
```

**finally when you are done with adding events,**

```ruby
response = client.perform
details = JSON.parse(response.response_body)
```
**if everything is ok,**

```ruby
{
    "id":"CAL-ED26AC71-807B-49B1-A81E-3956224A0CDC",
    "number_info":
        {
            "country_code":40,
            "country_iso_code":"RO",
            "carrier":"Orange",
            "is_mobile":true,
            "e164_format":"+40XXXXXXXXX",
            "formatting":"+40 XXX XXX XXX"
        }
}
```

For more info https://checkmobi.com/documentation.html#/place-call
