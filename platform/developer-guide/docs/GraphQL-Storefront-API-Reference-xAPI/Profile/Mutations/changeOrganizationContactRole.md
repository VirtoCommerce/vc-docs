# changeOrganizationContactRole ==~mutation~==

This mutation changes the role of an organization contact.

The caller needs the `xapi:my_organization:edit` permission. Starting with Profile Experience API 3.1027.0, the contact must be a member of the caller's current organization, taken from the `organization_id` claim of the access token. Otherwise, the mutation returns `Forbidden`.

Each role in `roleIds` must be in the store's [Membership roles whitelist](/platform/user-guide/latest/contacts/managing-organization-roles#membership-roles-whitelist). A role matches by ID or by name, ignoring case. Any other role returns the `RoleNotAllowed` error, and the roles are not changed. This check was added in Profile Experience API 3.1017.0.

## Arguments

The `InputChangeOrganizationContactRoleType!` provides the necessary input values to modify the role of an organization contact. 

| Argument                  | Description                                                              |
|---------------------------|--------------------------------------------------------------------------|
| `memberId`  ==String!==   | The Id of the organization contact whose role is being modified.         |
| `storeId`  ==String==     | The Id of the store whose Membership roles whitelist is used to check the roles. If omitted, the store of the contact's user account is used. |
| `roleIds`  ==[String!]==  | An array of role Ids or names representing the new roles assigned to the contact. |


## Possible returns

| Possible return                                          	            | Description                                         	|
|---------------------------------------------------------------------	|------------------------------------------------------	|
| [`CustomIdentityResultType`](../Objects/CustomIdentityResultType.md)  | The result of an identity-related operation.         	|

## Example

<div class="grid" markdown>

```graphql title="Mutation"
mutation changeOrganizationContactRole($command:  InputChangeOrganizationContactRoleType!){
  changeOrganizationContactRole(command:$command){
    succeeded
    errors
    {
      code
      description
    }
  }
}
```

```json title="Variables"
{
  "command":
  {
    "memberId": "237a4784-d25f-419e-b4d7-cf151393d1cc",
    "roleIds": ["org-maintainer","purchasing-agent"]
  }
}
```

</div>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../unlockOrganizationContact">← UnlockOrganizationContact mutation</a>
    <a href="../removeMemberFromOrganization">RemoveMemberFromOrganization mutation →</a>
</div>
