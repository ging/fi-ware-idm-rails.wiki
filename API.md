# Users

## Get a single user

```
GET /users/:id
```

```
{
  slug: "demo",
  id: 1,
  name: "Demo user",
  email: "demo@fi-ware.eu"
}
```

## Get authenticated user

```
GET /user?token=12342134234023437
```

## Create a new user

```
POST /users

{
  name: "Demo user",
  email: "demo@fi-ware.eu
  password: "demonstration"
}
```

```
{
  slug: "demo-user",
  id: 1,
  name: "Demo user",
  email: "demo@fi-ware.eu"
}
```

## Update user

```
PATCH /users/:id

{
  email: "new@fi-ware.eu
}
```

## Delete user

```
DELETE /users/:id
```