# Role ==~query~==

This connection allows you to get role by its name.

Starting with Profile Experience API 3.1027.0, the caller must have the `platform:security:read` permission, the same as for the REST roles endpoint. The permission is checked before the role is loaded, so a caller without it cannot find out whether a role exists.

## Arguments

| Argument                           	| Description                                                                                              	|
|------------------------------------	|----------------------------------------------------------------------------------------------------------	|
| `roleName` ==String!==           	  | The name of the role                                                                                     	|

## Possible returns

| Possible return                                                       	| Description                           	|
|-----------------------------------------------------------------------	|---------------------------------------	|
| [`RoleType`](../Objects/RoleType.md)     	                              | The role's information and attributes.	|

## Example

<div class="grid" markdown>

```graphql title="Query"
{
  role(roleName: "Store administrator") {
    id
    name
    permissions
  }
}
```

```json title="Return"
{
  "data": {
    "role": {
      "id": "store-admin",
      "name": "Store administrator",
      "permissions": [
        "storefront:user:view",
        "storefront:user:create",
        "storefront:organization:view",
        "storefront:user:delete",
        "storefront:organization:edit",
        "storefront:user:edit",
        "storefront:user:invite",
        "storefront:order:view",
        "storefront:order:changestatus"
      ]
    }
  }
}
```

</div>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../user">← User query</a>
    <a href="../vendor">Vendor query →</a>
</div>
