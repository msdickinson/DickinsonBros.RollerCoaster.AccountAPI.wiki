## Summary
 Creates new account and when an email is present sends activation email.

## Request

_Request_

```
POST /api/v1/Account/Create HTTP/1.1
Host: <string> 
Content-Type: application/json
X-Correlation-ID: <string Optional> 
Content-Length: <int>
{
    "password": <string MinLength=1>,
    "username": <string MinLength=8>,
    "email": <string Optional>
}
```

_Example_

```
POST /Account/Create HTTP/1.1
Host: localhost:5001
Content-Type: application/json
X-Correlation-ID: b15bc0e9-7998-4a4f-85c2-6c49cef16275
Content-Length: 114
{
    "password": "12345678",
    "username": "mark_12_9_2019_x7",
    "email": "mark_12_9_2019_x6@Testing.com"
}
```

## Successful

_Actions_
* Created In API
   * PasswordHash
   * Salt
   * ActivateEmailToken
   * EmailPreferenceToken 
   * EmailPreference - Set to "Any"
* RollerCoasterDB [Account].[Account] - Row Inserted
   * Username
   * PasswordHash
   * Salt
   * ActivateEmailToken
   * EmailPreferenceToken
   * Email
   * EmailPreference
* Email - If email exist in request sends email "Roller Coaster Maker - Activate Email"

_HTTP Response_

```
HTTP/1.1 200 OK
Date: <DateTime>
Content-Type: application/json; charset=utf-8
X-Correlation-ID: <string> 
api-supported-versions: 1.0
{
  "accessToken": <string>,
  "accessTokenExpiresIn": 900,
  "refreshToken": <string>,
  "refreshTokenExpiresIn": 7200,
  "tokenType": "Bearer"
}
```

## Bad Request
When any of the vaildation fails as defined in request

```
HTTP/1.1 400 Bad Request
Date: <DateTime>
Content-Type: application/json; charset=utf-8
X-Correlation-ID: <string>
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "traceId": <string>,
    "errors": {...}
```
## Conflict
When an account exists using the same email or username.

```
HTTP/1.1 409 Conflict
Date: <datetime>
Content-Length: 0
X-Correlation-ID: <string>
api-supported-versions: 1.0
```

## Server Error
In unexpected error occured server side.
```
HTTP/1.1 500 Internal Server Error
Date: <datetime>
Content-Length: 0
X-Correlation-ID: <string>
api-supported-versions: 1.0
```

