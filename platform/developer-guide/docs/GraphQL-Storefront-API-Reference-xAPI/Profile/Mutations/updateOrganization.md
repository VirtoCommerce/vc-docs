# updateOrganization ==~mutation~==

This mutation updates an organization.

The number of addresses in one request is limited to 100 by default. See [Input validation](../overview.md#input-validation).

## Arguments

The `InputUpdateOrganizationType!` represents the input object used to update an organization.

| Field                                                                                                 | Description                                               |
|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| `id`  ==String!==                                                                                     | The Id of the organization to be updated.                 |
| `name`  ==String==                                                                                    | The updated name of the organization.                     |
| `memberType`  ==String==                                                                              | The updated member type of the organization.              |
| `addresses` [ ==InputMemberAddressType== ](../Objects/InputMemberAddressType.md)                      | The updated addresses associated with the organization.   |
| `phones`  ==[String]==                                                                                  | The updated phone numbers associated with the organization.|
| `emails`  ==[String]==                                                                                  | The updated emails associated with the organization.       |
| `groups`  ==[String]==                                                                                  | The updated groups associated with the organization.       |
| `dynamicProperties` [ ==InputDynamicPropertyValueType== ](../Objects/InputDynamicPropertyValueType.md)| The updated dynamic properties of the organization.        |


## Possible returns

| Possible return                                          	| Description                         	|
|---------------------------------------------------------	|--------------------------------------	|
| [`Organization`](../Objects/OrganizationType.md)          | Information about the organization.  	|



## Example

<div class="grid" markdown>

```graphql title="Mutation"
mutation($command: InputUpdateOrganizationType!) {
  updateOrganization(command: $command) {
    id
    name
  }
}
```

```json title="Variables"
{
  "command": {
    "id": "f8512cf2aa004ead858c286b0141e856",
    "name": "org2.com"
  }
}
```

</div>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../createOrganization">← CreateOrganization mutation</a>
    <a href="../lockOrganizationContact">LockOrganizationContact mutation →</a>
</div>
