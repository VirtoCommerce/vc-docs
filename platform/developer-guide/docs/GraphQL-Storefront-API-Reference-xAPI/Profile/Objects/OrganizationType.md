# OrganizationType ==~object~==

This type contains various fields providing information about the organization.

## Fields

| Field                                                                                               	| Description                                               |
|----------------------------------------------------------------------------------------------------	|-----------------------------------------------------------|
| `id`  ==String!==                                     	                                            | The Id of the organization.                               |
| `outerId`  ==String==                                                                                 | The external Id of the organization.                      |
| `memberType`  ==String!==          	                                                                | The type of the organization.                             |
| `name`  ==String==                                 	                                                | The name of the organization.                            	|
| `status`  ==String==      	                                                                        | The status of the organization.                       	|
| `phones`  ==[String]!==  	                                                                            | The phone numbers associated with the organization.      	|
| `emails`  ==[String]!==         	                                                                    | The email addresses associated with the organization. 	|
| `groups`  ==[String]!==                                 	                                            | The groups to which the organization belongs.             |
| `seeObjectType`  ==String!==             	                                                            | The type of object that the organization is associated with. |
| `seoInfo(...)` [ ==SeoInfo== ](/platform/developer-guide/latest/GraphQL-Storefront-API-Reference-xAPI/Catalog/objects/SeoInfo)                              	    | Request related SEO info.                               	|
| `defaultBillingAddress` [ ==MemberAddressType== ](MemberAddressType.md)                               | The default billing address of the organization.        	|
| `defaultShippingAddress` [ ==MemberAddressType== ](MemberAddressType.md)        	                    | The default shipping address of the organization.       	|
| `addresses(...)` [ ==MemberAddressConnection== ](MemberAddressConnection.md)     	                    | A connection to a list of addresses associated with the organization. 	|
| `DynamicProperties(...)` [ ==DynamicPropertyValueType== ](/platform/developer-guide/latest/GraphQL-Storefront-API-Reference-xAPI/Cart/objects/dynamic-property-value-type) |   The dynamic properties of the organization.      |
| `description`  ==String==                                                     	                    | The description of the organization.                  	|
| `BusinessCategory`  ==String==                                                                      	| The business category of the organization.            	|
| `ownerId`  ==String==                                                                             	| The ID of the owner of the organization.               	|
| `parentId`  ==String==                                                                             	| The ID of the parent organization, if applicable.      	|
| `contacts(...)` [ ==ContactConnection== ](ContactConnection.md)                                      	| A connection to a list of contacts associated with the organization. Supports filtering by role and status so only members holding an allowed role or status are returned.	|
| `contactRoles(...)` [ ==[RoleType]== ](RoleType.md)                                                   | The distinct set of roles held by at least one member of the organization. Includes membership, organization, and global roles. Populates the role filter facet on the company members list.	|

## Contacts without active membership

The `contacts` list also contains people who were invited to the organization, rejected or removed. Starting with Profile Experience API 3.1033.0, only the following fields are filled for them:

* `id` and `memberType`.
* `status` and `statusInOrganization`.
* `isLockedInOrganization` and `rolesInOrganization`.
* `emails`.

Other fields, including names, phones and addresses, are empty until the contact accepts the invitation. In a custom frontend, show the email or a placeholder instead of the name. Locked members are returned with all fields.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../Queries/checkEmailUniqueness">← CheckEmailUniqueness query</a>
    <a href="../OrganizationConnection">OrganizationConnection →</a>
</div>
