## Authentication and Authorization

The IDM provides several authentication mechanisms. Any of them is valid to access the SCIM 2.0 API.  

* We can access the API using a common web browser from the UI.
* We can use the session token mechanism, as explained in [https://github.com/ging/fi-ware-idm/blob/master/API.md](https://github.com/ging/fi-ware-idm/blob/master/API.md).

The access to the SCIM 2.0 API is only allowed for administrators, access attempts performed by non-admin users will be responded with HTTP 401 (Unauthorized).



## Users SCIM API

### List users

```
GET /v2/users/
```

```
{"schemas":["urn:scim:schemas:core:2.0:ListResponse"],"totalResults":13,"Resources": [....]}
```

### Get info about a user

```
GET /v2/users/:actorId
```

```
{"schemas":["urn:scim:schemas:core:2.0:User"],"id":1, "actorId":17, ....}  
```

### Create a user

```
POST /v2/users/
```

Params example:
```

{
"user"=>
{"name"=>"Demo",
"email"=>"demo@demo.com",
"password"=>"my_pass",
"password_confirmation"=>"my_pass"},
}
```

### Edit a user

```
PUT /v2/users/:actorId
```

### Destroy a user

```
DELETE /v2/users/:actorId
```

## Organizations SCIM API

### List organizations

```
GET /v2/organizations/
```

```
{"schemas":["urn:scim:schemas:core:2.0:ListResponse"],"totalResults":1,"Resources":[....]}
```

### Get info about an organization

```
GET /v2/organization/:actorId
```

```
{"schemas":["urn:scim:schemas:core:2.0:Organization"],"id":1, "actorId":17, ....}  
```

### Create an organization

```
POST /v2/organizations/
```

Params example:

```

{
"organization"=>
   {
   "name"=>"Name of the organization",
   "owners"=>"1,6,7",
   "description"=>"description"
   "author_id"=>1,
   "user_author_id"=>1,
   "owner_id"=>1
   }
}
```

### Edit an organization

```
PUT /v2/organizations/:actorId
```

### Destroy an organization

```
DELETE /v2/organizations/:actorId
```

## Service provider SCIM API

### Get service provider configuration

```
GET /v2/ServiceProviderConfigs
```

```
{
"schemas":["urn:scim:schemas:core:2.0:ServiceProviderConfig"],
"documentationUrl":"https://tools.ietf.org/html/draft-ietf-scim-core-schema-02",
"totalUsers":"200","totalOrganizations":"50","totalResources":"250"
}
```