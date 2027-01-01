# Integrate a CRM

You can connect a CRM, such as Microsoft Dynamics 365 or Salesforce, to Virto Commerce through the Customer REST API, webhooks, and events. By default, Virto Commerce keeps its own copy of contacts and organizations, so buyers can still sign in and order when the CRM is unavailable. You can also [read customers live from the CRM](#read-customers-live-from-crm).

## Plan data flows

The table below shows the usual direction for each type of data:

| Data | Direction | How |
| --- | --- | --- |
| Organizations and contacts | CRM to Virto Commerce | Customer REST API |
| Changes to organizations and contacts | Virto Commerce to CRM | Webhooks or Event Bus |
| Orders | Virto Commerce to CRM | Webhooks or Event Bus |
| Product views of signed-in buyers | Virto Commerce to CRM | Webhooks or Event Bus, with the [Recommendations module](/platform/user-guide/latest/recommend/overview) |

## Match records

Organizations and contacts have an `OuterId` field. Store the CRM identifier there. To find a record by its CRM identifier, use `POST /api/members/search`:

```json
{
  "memberType": "Contact",
  "outerIds": ["<CRM contact ID>"],
  "deepSearch": true
}
```

Without `deepSearch`, the search returns only records that do not belong to an organization.

## Send customers to Virto Commerce

To load customers from the CRM:

1. Create a user for the integration and give it an [API key](/platform/user-guide/latest/security/api-key).
1. Create organizations with `POST /api/organizations/bulk`. For a company hierarchy, create the parent first and set `ParentId` in its child organizations.
1. Find the Virto Commerce IDs of the new organizations by `OuterId`.
1. Create contacts with `POST /api/contacts/bulk`. List the organization IDs in the `Organizations` field.
1. Send later changes with `PATCH /api/organizations/{id}` and `PATCH /api/contacts/{id}`. They [update only the fields you send](update-using-patch.md).

!!! note
    A contact is not a sign-in account. To give a contact access to your store, [invite them](/platform/user-guide/latest/contacts/managing-contacts#invite-contacts).

## Send changes to CRM

Subscribe to these events with [Webhooks](../../Fundamentals/Event-Driven-Development/webhooks.md) or [Event Bus](../../Fundamentals/Event-Driven-Development/event-bus.md):

| Event | When it is raised |
| --- | --- |
| `VirtoCommerce.CustomerModule.Core.Events.MemberChangedEvent` | A contact or an organization is created, changed, or deleted. |
| `VirtoCommerce.OrdersModule.Core.Events.OrderChangedEvent` | An order is created, changed, or deleted. |
| `VirtoCommerce.XRecommend.Core.Events.HistoricalEventChangedEvent` | A signed-in buyer views a product, adds it to the cart, or orders it. |

An order contains `OrganizationId` and `CustomerId`, the ID of the buyer's user account. To get the contact with its CRM identifier, use `GET /api/members/accounts/{userId}`.

## Prevent repeated updates

When your integration updates a contact or an organization, Virto Commerce raises `MemberChangedEvent`, as it does for any other change. Without a check, the same change goes back to the CRM, and the two systems can keep updating each other.

To prevent this, add `ModifiedBy` to the webhook fields and skip the events that contain the name of your integration user.

## Read customers live from CRM

If customer records must stay only in the CRM, a custom module can replace the customer services with calls to the CRM. Virto Commerce then does not store contacts and organizations. Replace the following services:

| Service | What it does |
| --- | --- |
| `IMemberService` | Reads and saves contacts and organizations. |
| `IMemberSearchService` | Finds contacts and organizations. |
| `IAddressSearchService` | Finds the saved addresses of a contact or an organization. |

Register your implementations in the **Module.cs** file of your module:

```csharp title="Module.cs"
serviceCollection.AddTransient<IMemberService, CrmMemberService>();
serviceCollection.AddTransient<IMemberSearchService, CrmMemberSearchService>();
serviceCollection.AddTransient<IAddressSearchService, CrmAddressSearchService>();
```

Add a dependency on `VirtoCommerce.Customer` to your **module.manifest**, so that your module loads after the Customer module.

The following store features depend on these services:

* **Sign-in**: User accounts stay in Virto Commerce. Each account is linked to its contact through `MemberId`, so your service must return the contact for this ID.
* **Organizations and roles**: The list of a contact's organizations comes from your service. The roles in each organization stay in Virto Commerce and are linked by user ID and organization ID, so these IDs must not change.
* **Search**: The default keyword search uses an index built from the Virto Commerce database. Your search service must send keyword queries to the CRM.

!!! note
    The store calls these services while buyers browse and order, so the CRM must respond quickly and be available at all times. If it cannot, keep a synced copy instead.

![Readmore](media/readmore.png){: width="25"} [Connect your ERP](connecting-your-erp.md)

![Readmore](media/readmore.png){: width="25"} [Integration failure handling](../../Operations/integration-failure-handling.md)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../connecting-your-erp">← Connecting your ERP</a>
    <a href="../feature-flags">Using feature flags →</a>
</div>
