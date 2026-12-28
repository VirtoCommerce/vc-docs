# xProfile

The **xProfile** module provides high performance search queries for user, organization, contacts, and passwords data.

| Queries                                                             	| Objects                                        	| Mutations|
|--------------------------------------------------------------------	|-------------------------------------------------	|----------|
| [Organization](Queries/organization.md)<br> [Organizations](Queries/organizations.md)<br>[Contact](Queries/contact.md)<br>[Contacts](Queries/contacts.md)<br>[User](Queries/user.md)<br>[Role](Queries/role.md)<br> [vendor](Queries/vendor.md)<br>	[requestPasswordReset](Queries/requestPasswordReset.md)<br> [validatePassword](Queries/validatePassword.md) <br>[checkUsernameUniqueness](Queries/checkUsernameUniqueness.md) <br>[checkEmailUniqueness](Queries/checkEmailUniqueness.md)| [Organization](Objects/OrganizationType.md)<br> [OrganizationConnection](Objects/OrganizationConnection.md)<br> [OrganizationEdge](Objects/OrganizationEdge.md)<br> [ContactType](Objects/ContactType.md)<br> [ContactConnection](Objects/ContactConnection.md)<br> [ContactEdge](Objects/ContactEdge.md) <br>[User](Objects/UserType.md)<br> [InputCreateUserType](Objects/InputCreateUserType.md)<br> [InputCreateApplicationUserType](Objects/InputCreateApplicationUserType.md)<br> [InputUpdateApplicationUser](Objects/InputUpdateApplicationUserType.md)<br> [InputApplicationUserLoginType](Objects/InputApplicationUserLoginType.md)<br> [CustomIdentityResultType](Objects/CustomIdentityResultType.md)<br> [IdentityResultType](Objects/IdentityResultType.md)<br> [IdentityErrorType](Objects/IdentityErrorType.md)<br> [IdentityErrorInfoType](Objects/IdentityErrorInfoType.md)<br>[Role](Objects/RoleType.md)<br> [InputAssignRoleType](Objects/InputAssignRoleType.md)<br> [InputUpdateRoleInnerType](Objects/InputUpdateRoleInnerType.md) <br> [InputAssignPermissionType](Objects/InputAssignPermissionType.md) <br>[InputAssignPermissionScopeType](Objects/InputAssignPermissionScopeType.md) <br>[Member](Objects/MemberType.md)<br>[MemberAddressType](Objects/MemberAddressType.md)<br> [MemberAddressConnection](Objects/MemberAddressConnection.md)<br> [MemberAddressEdge](Objects/MemberAddressEdge.md)<br> [InputMemberAddressType](Objects/InputMemberAddressType.md)<br> [InputDynamicPropertyValueType](Objects/InputDynamicPropertyValueType.md)<br> [RequestRegistrationType](Objects/RequestRegistrationType.md)<br> [RegisterOrganizationType](Objects/RegisterOrganizationType.md)<br> [RegisterContactType](Objects/RegisterContactType.md)<br> [RegisterAccountType](Objects/RegisterAccountType.md)<br> [AccountCreationResultType](Objects/AccountCreationResultType.md)<br> [InputRegisterOrganizationType](Objects/InputRegisterOrganizationType.md)<br> [InputRegisterContactType](Objects/InputRegisterContactType.md)<br> [InputRegisterAccountType](Objects/InputRegisterAccountType.md)<br> [RegistrationErrorType](Objects/RegistrationErrorType.md)<br> [InputRegisterByInvitationType](Objects/InputRegisterByInvitationType.md)<br> [InputResetPasswordByTokenType](Objects/InputResetPasswordByTokenType.md)<br> [InputChangePasswordType](Objects/InputChangePasswordType.md)<br> [rating](Objects/rating.md)|[createContact](Mutations/createContact.md)<br> [updateContact](Mutations/updateContact.md)<br>[deleteContact](Mutations/deleteContact.md)<br>[confirmEmail](Mutations/confirmEmail.md)<br>[sendVerifyEmail](Mutations/sendVerifyEmail.md) <br>[createUser](Mutations/createUser.md)<br>[updateUser](Mutations/updateUser.md)<br> [inviteUser](Mutations/inviteUser.md)<br> [deleteUsers](Mutations/deleteUsers.md)<br> [createOrganization](Mutations/createOrganization.md)<br>[updateOrganization](Mutations/updateOrganization.md)<br>[lockOrganizationContact](Mutations/lockOrganizationContact.md)<br>[unlockOrganizationContact](Mutations/unlockOrganizationContact.md)<br>[changeOrganizationContactRole](Mutations/changeOrganizationContactRole.md)<br>[removeMemberFromOrganization](Mutations/removeMemberFromOrganization.md)<br> [updateRole](Mutations/updateRole.md) <br> [updateMemberAddresses](Mutations/updateMemberAddresses.md)<br>[deleteMemberAddresses](Mutations/deleteMemberAddresses.md)<br> [updateMemberDynamicProperties](Mutations/updateMemberDynamicProperties.md)<br> [requestRegistration](Mutations/requestRegistration.md)<br> [registerByInvitation](Mutations/registerByInvitation.md)<br> [resetPasswordByToken](Mutations/resetPasswordByToken.md)<br> [changePassword](Mutations/changePassword.md)<br> |


## Input validation

The mutations of the xProfile module validate names, addresses and other text fields. A request that breaks a rule returns an error with the `VALIDATION` code, and `errorCode` in its extensions names the rule. The `requestRegistration` and `registerByInvitation` mutations return the errors in their result instead.

The following length limits apply to addresses:

| Field | Maximum length |
| --- | --- |
| Address name | 256 |
| First, last and middle name | 128 |
| Region name, country name | 128 |
| Region Id, key, outer Id | 128 |
| Country code | 64 |
| Postal code, zip | 32 |

Starting with Profile Experience API 3.1035.0, the number of addresses is also limited:

| Limit | Default | Applies to |
| --- | --- | --- |
| Addresses in one request | 100 | [updateMemberAddresses](Mutations/updateMemberAddresses.md), [updateContact](Mutations/updateContact.md), [updateOrganization](Mutations/updateOrganization.md), [requestRegistration](Mutations/requestRegistration.md) |
| Addresses of one contact or organization | 1000 | [updateMemberAddresses](Mutations/updateMemberAddresses.md) |

For a request over a limit, the rule is `TooManyAddresses`. A contact or an organization that already has more addresses keeps them, and you can still change or delete them.

!!! note
    The `updateContact` and `updateOrganization` mutations check the contact or organization after your changes are applied. If a stored address already breaks a rule, the next update returns an error until you correct the address.

You can change the limits and rules in [appsettings.json](../../Configuration-Reference/appsettingsjson.md#frontendsecurity).

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-profile-experience-api/releases)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-profile-experience-api/releases/latest)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../xPickup/overview">← xPickup module overview</a>
    <a href="../Queries/organization">Organization query →</a>
</div>
