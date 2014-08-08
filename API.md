# Users

## Get a single user

```
GET /users/:id
```

```
{
  id: 1,
  actorId: 1,
  nickName: "demo",
  displayName: "Demo user",
  email: "demo@fi-ware.eu",
  roles: [
    {
      id: 1,
      name: "Manager"
    },
    {
      id: 7
      name: "Ticket manager"
    }
  ],
  organizations: [
    {
       id: 1,
       actorId: 2,
       displayName: "Universidad Politecnica de Madrid",
       roles: [
         {
           id: 14,
           name: "Admin"
         }
      ]
    }
  ]
}
```

## Get authenticated user

```
GET /user?token=12342134234023437
```

# Applications

## Get applications from actor (user or organization)

```
GET /applications.json?actor_id=1&access_token=2YotnFZFEjr1zCsicMWpAA
```

```
[
  {
    id: 1,
    name: "Dummy",
    description: "FI-WARE demo application",
    url:"http://dummy.fi-ware.eu/"
  }
]
```

# SCIM 2.0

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
