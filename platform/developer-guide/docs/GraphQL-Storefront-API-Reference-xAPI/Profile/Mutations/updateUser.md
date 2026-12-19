# updateUser ==~mutation~==

This mutation updates the profile fields of the caller's own user account.

Starting with Profile Experience API 3.1027.0:

* A caller who is not an administrator can update only their own account. A request for another user returns `Forbidden`.
* The mutation applies only `email`, `phoneNumber` and `photoUrl`. All other input fields, such as `roles`, `userType`, `userName` and `storeId`, keep their stored values. The mutation still returns `succeeded: true`.
* Changing the email sets `emailConfirmed` to `false`.
* An `id` that does not exist returns `succeeded: false` with the "User not found." error.

!!! note
    In Profile Experience API 3.1026.0, a caller with the `platform:security:update` permission could still update other users and their roles through this mutation. Version 3.1027.0 removed this path. To manage roles, user type or other security data, use the Platform security API (`/api/platform/security/*`). To apply more profile fields, override `UpdateUserCommandHandler.GetUserWithProfileChangesOnly` in your solution.

## Arguments

The `InputUpdateUserType!` represents the input object for updating a user.

| Field                                                                                                  | Description                                                                             |
|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| `applicationUser` [==InputUpdateApplicationUserType==](../Objects/InputUpdateApplicationUserType.md) | The user to update. The input type requires `id`, `email`, `userName`, `userType` and `securityStamp`, but only `email`, `phoneNumber` and `photoUrl` are applied. |

## Possible returns

| Possible return                                          	| Description                                                       	|
|---------------------------------------------------------	|--------------------------------------------------------------------	|
| [`IdentityResultType`](../Objects/IdentityResultType.md)  | The result of an identity-related operation.                        	|


## Example

<div class="grid" markdown>

```graphql title="Mutation"
mutation updateUser($command: InputUpdateUserType!) {
  updateUser(command: $command) {
    succeeded
    errors {
      code
      description
    }
  }
}
```

```json title="Variables"
{
  "command": {
    "applicationUser": {
      "id": "916abee5-1b4d-4f1f-80f2-8be0a55cf011",
      "userName": "graphqlTestUserName2",
      "userType": "Customer",
      "securityStamp": "",
      "email": "graphql2@test.local",
      "phoneNumber": "+1 555 0100"
    }
  }
}
```

</div>

This example changes the email and phone number of the caller's own account. The values of `userName`, `userType` and `securityStamp` are required by the input type but are not saved.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../createUser">← CreateUser mutation</a>
    <a href="../inviteUser">InviteUser mutation →</a>
</div>
