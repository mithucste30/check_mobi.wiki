**Using the account API you can retrieve your account details like email, available cash credits, expiration date, monthly usage, etc.**

```ruby
client = CheckMobi::Resources::MyAccount.new
response = client.perform
details = JSON.parse(response.response_body)
```
**if everything is ok,**
```ruby
{
  "email": "johndoe@example.com",
  "subscription": {
    "id": 1,
    "name": "Startup",
    "limit": 10000
  },
  "cli_validations": 0,
  "sms_validations": 0,
  "ivr_validations": 0,
  "sms_api": 0,
  "voice_api": 0,
  "expiration_date": 1506891600,
  "credit_balance": 410,
  "call_per_minute": 5,
  "sms_per_minute": 5,
  "max_concurrent_calls": 5
}
```

For more info https://checkmobi.com/documentation.html#/account-details