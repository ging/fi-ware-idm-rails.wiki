There is already a deployed instance of the FI-WARE IdM available at https://idm.lab.fi-ware.eu/

## Register your user account

In order to start using the FI-WARE IdM, [you must first register your own account](https://idm.lab.fi-ware.eu/users/sign_up).

## Register your application

The next step is [registering you own application](https://idm.lab.fi-ware.eu/site/clients/new). The `Callback URL` attribute is a mandatory parameter used in OAuth2 authentication. The IdM provides you with a `Client ID` and a `Client Secret` which are used in OAuth2

## OAuth2 Authentication

The FI-WARE IdM complies with the OAuth2 standard described in [RFC 6749](http://tools.ietf.org/html/rfc6749). The common authentication steps are retrieving an access code and exchanging that access code for a real token

### Get Access Code Request

```http
GET /authorize?response_type=code&client_id=1&state=xyz
&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcallback_url HTTP/1.1
Host: idm.lab.fi-ware.eu
```

```http
HTTP/1.1 302 Found
Location: https://client.example.com/callback_url?code=SplxlOBeZQQYbYS6WxSbIA
&state=xyz
```

### Get Access Token Request

```http
POST /token HTTP/1.1
Host: idm.lab.fi-ware.eu
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcallback_url
```

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
    "access_token":"2YotnFZFEjr1zCsicMWpAA",
    "token_type":"bearer",
    "expires_in":3600,
    "refresh_token":"tGzv3JOkF0XG5Qx2TlKWIA",
}
```