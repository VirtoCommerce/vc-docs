# Manage Product Configurations  

With the new configurable product feature, you can offer products that adapt to your customers' unique needs by allowing them to choose from available options. In Virto Commerce, we call customizable parts of the product **sections**, and the choices for each part of the product **options**. To make a product configurable:  

1. [Enable the configuration feature for the product.](#enable-configuration-feature)  
1. [Define sections and options.](#add-sections-and-options)  

You can also [show a section only when it applies](#show-sections-conditionally) and [sell kits and bundles](#sell-kits-and-bundles).

## Enable configuration feature

To enable the configuration feature for any product:

1. Click **Catalog** in the main menu.
1. In the next blade, select the catalog with the product you want to make configurable.
1. In the next blade, select your product.
1. In the next blade, click the **Configuration** widget.
1. In the **Product configuration** blade, switch the configuration option to on.

Now, you can add configurations to your product.

## Add sections and options

Let's add sections, each representing customizable parts of the product, and options, representing the choices for each part of the product. As an example, let's add the following:

<table border="1">
  <thead>
    <tr>
      <th>Section</th>
      <th>Options</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Layers</td>
      <td>
        <ul>
          <li>Top: White / Bottom: White</li>
          <li>Top: Chocolate / Bottom: White</li>
          <li>Top: Chocolate / Bottom: Chocolate</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Filling</td>
      <td>
        <ul>
          <li>Lemon tea</li>
          <li>Apple crumble</li>
          <li>Strawberry</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Decoration</td>
      <td>
        <ul>
          <li>Lily</li>
          <li>Flowers</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

!!! note
    Options are selected from existing catalog items, so ensure they are [added to a catalog](managing-products.md#add-item-to-physical-catalog) before assigning them to sections.  


To add sections and options:

1. In the **Product configuration** blade, click **Add section** in the toolbar.
1. Fill in the following fields:

    ![Add sections](media/add-section.png){: style="display: block; margin: 0 auto;" }

    1. Select **Type of section**:

        * **Product**: Add another product as part of the configuration by clicking **Add options** in the toolbar.

            ![Product type](media/adding-product-type-option.gif)

            The product options appear on the Frontend:

            ![Product options](media/product-options.png)

        * **Text**: Enter custom or predefined text.

            ![Text type](media/adding-text-type-option.gif)

            The predefined text appears on the Frontend:

            ![Predefined text](media/predefined-text.png)
            <br>
            <br>
            For the **Text** section, you can configure the following additional settings:

            ![Text settings](media/text-settings.png)
            <br>
            <br>
        * **File**: Upload a file.

            ![File type](media/adding-text-type-option.gif)

            The file upload section appears on the Frontend:

            ![Logo upload](media/logo-upload.png)

    !!! note
        In Frontend 2.66.0 and higher, a section with ten or more products is shown as a list with search and filters. The filters come from the product properties in which the options differ, so fill in these properties. See [Configurable products](/storefront/user-guide/latest/shopping/configurable-products).

    1. To make an option required, switch this option to on in the section description blade:
    
        ![Required option on](media/required-option-on.png){: style="display: block; margin: 0 auto;" }
    
        This ensures that users must select one of the available options when configuring the product on the Frontend:

        ![Required option on Frontend](media/required-option-on-frontend.png){: style="display: block; margin: 0 auto;" }

      If you switch this option to off, a **None** option automatically appears in the list on the Frontend. This allows users to skip selecting an option for that section when configuring their product:

      ![Non-required option](media/none-option.png){: style="display: block; margin: 0 auto;" }

    1. To set any option as the default:

        1. Click **Options** in the section details blade.
        1. Select an option from the list.
        1. Turn the **Default** option to on:

            ![Default options](media/setting-default-options.gif)

        On the Frontend, the selected option is set as default:

        ![Default options on the Frontend](media/default-options-frontend.png)

1. Click **Confirm** in the toolbar.
1. Your options appear in the options list of the previous blade. Click **OK** to save the changes.
1. Repeat these steps to add all the required sections and options. The sections appear in the **Product configuration** blade:

    ![Added sections](media/added-sections.png){: style="display: block; margin: 0 auto;" }

    !!! note
        Drag and drop the sections to configure the order of their appearance on the Frontend.

1. Click **Save** in the toolbar to save the changes.

On the Frontend, you can identify configurable products by the **Customize** button instead of the **Add to cart** button:

![Customize button](media/customize-button.png){: style="display: block; margin: 0 auto;" }

The added sections appear under the product description:

![Sections on frontend](media/configurable-products-on-frontend.png){: style="display: block; margin: 0 auto;" }

## Show sections conditionally

A section can depend on another section. It stays hidden until that section has a value, so buyers see only the choices that apply.

To make a section conditional, select the section it depends on in the **Active when section has value** field. By default, a section is always active.

If a conditional section is also required, buyers must fill it in only when it is shown.

## Sell kits and bundles

A kit is a configurable product whose sections list component products with quantities:

* Each section can be required or optional.
* Each section can have a default option.
* Buyers swap components within a section.

The kit price is the kit's own price plus the price of each selected component multiplied by its quantity. The component's tier price for that quantity applies.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../managing-product-variations">← Managing product variations</a>
    <a href="../setting-product-availability">Managing product availability →</a>
</div>