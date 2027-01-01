# Run Queries

To create and run custom SQL queries, follow these steps:

<div>
  <script async src="https://js.storylane.io/js/v2/storylane.js"></script>
  <div class="sl-embed" style="position:relative;padding-bottom:calc(49.57% + 25px);width:100%;height:0;transform:scale(1)">
    <iframe loading="lazy" class="sl-demo" src="https://virtocommerce.storylane.io/demo/dayxaes9xnmr?embed=inline" name="sl-embed" allow="fullscreen" allowfullscreen style="position:absolute;top:0;left:0;width:100%!important;height:100%!important;border:1px solid rgba(63,95,172,0.35);box-shadow: 0px 0px 18px rgba(26, 19, 72, 0.15);border-radius:10px;box-sizing:border-box;"></iframe>
  </div>
</div>

Each query needs a connection string whose name starts with `SqlQueries.` and that uses a [read-only database account](security-and-upgrade.md#prepare-connection-string).

To save a report as PDF, use the **Save as PDF** option of the browser print dialog.

!!! info
    Database connection strings are preconfigured within the Cloud environment. Once activated, these connections become available automatically after the SQL Queries module is installed. The list of Cloud-connected databases will then appear in the module interface without requiring additional configuration.

## Report sales per seller

In a marketplace, each order line stores the ID of its seller in the `VendorId` column. Group order lines by this column to report sales per seller, and export the result to CSV. A marketplace order is split into seller orders, so count either the customer orders or the seller orders, not both.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← SQL Queries module overview</a>
    <a href="../security-and-upgrade">Security and upgrade →</a>
</div>