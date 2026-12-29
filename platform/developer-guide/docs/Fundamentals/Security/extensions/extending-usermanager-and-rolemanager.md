# ASP.NET Identity UserManager and RoleManager Extension

Virto Commerce has a custom implementation of default `UserManager` and `RoleManager`, which is [VirtoCommerce.Platform.Web.Security.CustomUserManager](https://github.com/VirtoCommerce/vc-platform/blob/dev/src/VirtoCommerce.Platform.Security/CustomUserManager.cs) and [VirtoCommerce.Platform.Web.Security.CustomRoleManager](https://github.com/VirtoCommerce/vc-platform/blob/dev/src/VirtoCommerce.Platform.Security/CustomRoleManager.cs), respectively.

## Override UserManager with custom implementation

The Virto Commerce custom User Manager is registered in the DI as the `UserManager` type and a factory method, which allows using UserManager within the scoped requests.

```csharp title="module.cs"
public void Initialize(IServiceCollection serviceCollection) 
{
  ...
  serviceCollection.AddScoped<UserManager<ApplicationUser>, MyCustomUserManager>();
  ...
}
```

Custom `RoleManager` is registered similarly.

## Usage

You can get both user and role managers by adding the respective factory to your service constructor:

```csharp
 public class MyCoolService 
    {
        private readonly Func<UserManager<ApplicationUser>> _userManagerFactory;
        private readonly Func<RoleManager<Role>> _roleManagerFactory;

        public MyCoolService(Func<UserManager<ApplicationUser>> userManagerFactory, Func<RoleManager<Role>> roleManagerFactory)
        {
            _userManagerFactory = userManagerFactory;
            _roleManagerFactory = roleManagerFactory;
        }

        public void DoMyCoolWork()
        {
            using var userManager = userManagerFactory();
            using var roleManager = roleManagerFactory();
            ...
        }
    }
```

!!! note
	In common cases, you do not need to get User or Role Manager directly by type. You can use factories instead.

## Lock users from code

To lock a user from an admin action, a background job or a module, use `IUserLockoutService`. It is available from Platform 3.1120.0:

```csharp
var result = await userLockoutService.LockAsync(user);
```

| Method | Result |
| --- | --- |
| `LockAsync` | Locks the user permanently and ends all their sessions. If the user is locked but some sessions could not be ended, the result has the `CommonErrorDescriber.SessionsNotTerminatedCode` error code, and you can repeat the call. |
| `UnlockAsync` | Removes the lock and resets the number of failed sign-in attempts. |

The service has a scoped lifetime. In a singleton, inject `IScopedFactory<IUserLockoutService>`.

!!! warning
    A lockout set through `UserManager.SetLockoutEndDateAsync` does not end the sessions of the user. If your module locks users this way, replace the call with `LockAsync`.

![Readmore](../media/readmore.png){: width="25"} [UserManager TUser Class in ASP.NET Core Identity](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.identity.usermanager-1?view=aspnetcore-6.0)
    
![Readmore](../media/readmore.png){: width="25"} [RoleManager TRole Class in ASP.NET Core Identity](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.identity.rolemanager-1?view=aspnetcore-6.0)
    
![Readmore](../media/readmore.png){: width="25"} [Custom user management in ASP.NET Core MVC with Identity](https://codewithmukesh.com/blog/user-management-in-aspnet-core-mvc/)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../extending-authorization-policies">← Extending authorization policies </a>
    <a href="../adding-azure-as-sso-provider">Azure AD as SSO provider →</a>
</div>
