#### Unauthorized (HTTP Status - **401**)

```json
{
  "message": "Unauthorized",
}
```
  
#### Forbidden (HTTP Status - **403**)

```json
{
  "message": "You are not permitted to access this resource",
}
```

#### Validation Error (HTTP Status - **422**)

```json
{
  "message": "{{ validation message }}",
}
```

  

#### Internal Server Error (HTTP Status - **500**)

```json
{
  "message": "Just patching things up. This'll be over in a jiffy!",
}
```