**Whenever a request is successful or not you can verify like this**

```ruby
client = SomeClientClass.new
response = client.perofrm

response.is_successful #=> true or false

response.status_code #=> 2xx or 4xx (http status code)
```

**Don't get confused with CheckMobi code and http status code.** They are diffierent. Checkmobi provides some code to identify the problem. To the get details list of code check this [link](https://checkmobi.com/account.html#/documentation/api-response).

**To get CheckMobi code,**

```ruby
response.code
```

**If the request is not successful you can get reason in plain text**

```ruby
response.reason
```