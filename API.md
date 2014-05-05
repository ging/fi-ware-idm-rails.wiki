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

## Get service provider configuration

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
