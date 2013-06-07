## Get access_token using user credentials and client credentials

This step uses the [Resource Owner Password Credentails Grant](http://tools.ietf.org/html/rfc6749#section-4.3)  type.

The request must include an Authorization header with the client credentials.

```
POST /oauth2/token HTTP/1.1
Host: idm.lab.fi-ware.eu
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=demo&password=A3ddj3w
```

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token":"2YotnFZFEjr1zCsicMWpAA",
  "expires_in":3600,
  "refresh_token":"tGzv3JOkF0XG5Qx2TlKWIA"
}
```

## Get client information and roles

```
GET /user?access_token=2YotnFZFEjr1zCsicMWpAA
```

```
{
  slug: "demo",
  id: 1,
  name: "Demo user",
  email: "demo@fi-ware.eu",
  roles: [
    {
      id: 1,
      name: "Admin"
    },
    {
      id: 7
      name: "Ticket manager"
    }
  ]
}
```