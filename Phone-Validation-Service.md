## 1. Request Validation

```ruby
client = CheckMobi::Resources::PhoneValidation::RequestValidation.new(
           number: '+xxxxxxx', # => phone_number
           type: 'cli', # allowed values are: sms, ivr, cli, reverse_cli
           language: 'en-AU', # => if not provided default is set to en-US
           notification_callback: 'http://a_valid_url',
           platform: 'web' # => allowed values:  ios, android, web, desktop
        )

response = client.perform
validation_info = JSON.parse(response.response_body)
```

**if everything works fine you will get like this,**

```ruby
{
    "id":"CLI-ED26AC71-807B-49B1-A81E-3956224A0CDC", 
    "type":"cli",
    "dialing_number":"+40XXXXXXXXX", 
    "validation_info":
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
For more info https://checkmobi.com/documentation.html#/request_validation

## 2. Verify PIN
```ruby
client = CheckMobi::Resources::PhoneValidation::VerifyPin.new(
           id: 'id',
           pin: 'pin',
           use_server_hangup: true # => default is false
         )

response = client.perform
pin_verification_info = JSON.parse(response.response_body)
```
**if everything is Ok you will get,**
```ruby
{
    "number":"+40XXXXXXXXX",
    "validated":true,
    "validation_date":1416946931,
    "charged_amount": 0.1
}
```

For more info https://checkmobi.com/documentation.html#/verify_pin

## 3. Validation Status
```ruby
client = CheckMobi::Resources::PhoneValidation::ValidationStatus.new(id: 'id')
response = client.perform
validation_status_info = JSON.parse(response.response_body)
```
**if everything is Ok you will get,**
```ruby
{
    "number":"+40XXXXXXXXX", 
    "validated":true, 
    "validation_date":1416946931,
    "charged_amount": 0.1
}
```
For more info https://checkmobi.com/documentation.html#/validation_status