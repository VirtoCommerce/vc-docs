# inviteUser ==~mutation~==

This mutation allows to invite users.

The caller needs the `xapi:my_organization:user:invite` permission. Starting with Profile Experience API 3.1027.0, a caller who is not an administrator must pass `organizationId`. The organization must be one the caller belongs to, and `storeId` must match the caller's store. Otherwise, the mutation returns `Forbidden`.

When `organizationId` is set, each role in `roleIds` must be in the store's [Membership roles whitelist](/platform/user-guide/latest/contacts/managing-organization-roles#membership-roles-whitelist). A role matches by ID or by name, ignoring case. Any other role returns the `RoleNotAllowed` error, and no invitation is sent. This check was added in Customer module 3.1023.0.

## Arguments

The `InputInviteUserType!` represents the input for inviting users.

| Field                                     | Description                                                                       |
|-------------------------------------------|-----------------------------------------------------------------------------------|
| `storeId`  ==String!==                    | The Id of the store for which the user is being invited.                          |
| `organizationId`  ==String==              | The Id of the organization to which the invited user will be associated. Required for callers who are not administrators. The caller must belong to this organization. |
| `urlSuffix`  ==String==                   | The URL suffix to be appended to the invitation URL.                              |
| `emails` [ ==String!== ]                  | An array of email addresses of the users to be invited.                           |
| `message`  ==String==                     | A message to include in the invitation email.                                     |
| `roleIds` [ ==String!== ]                 | An array of role Ids or names to assign to the invited users. With `organizationId`, each role must be in the store's Membership roles whitelist. |
| `customerOrderId`  ==String==             | The customer order Id to be associated with this user. <br> It is added to the invite url link in the notification​. |


## Possible returns

| Possible return                                          	             | Description                                	|
|------------------------------------------------------------------------|---------------------------------------------	|
| [`CustomIdentityResultType`](../Objects/CustomIdentityResultType.md)   | The outcome of identity-related operations. 	|

## Example

<div class="grid" markdown>

```graphql title="Mutation"
mutation inviteUSer ($command: InputInviteUserType!){
  inviteUser(command:$command)
  {
    succeeded
    errors {
      parameter
      code
      description
    }
  }
}
```

```json title="Variables"
{
  "command": {
    "storeId": "Electronics",
    "organizationId": "72c4d52a-9504-4704-8009-6335f68ad092" ,
    "emails":
    [
      "test_user@test1.com",
      "test_user@test2.com"
    ]
  }
}
```

</div>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../updateUser">← UpdateUser mutation</a>
    <a href="../deleteUsers">DeleteUsers mutation →</a>
</div>
