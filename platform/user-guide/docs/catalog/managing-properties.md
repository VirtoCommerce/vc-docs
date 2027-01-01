# Manage Properties

For enhanced product filtering and search, let's configure [catalog properties](../glossary.md#catalog-property). They allow customers to filter and search for products based on specific attributes. On the Frontend, they are displayed as filtering facets. In this guide, we are going to create the following properties displayed as facets:

![Facets](media/properties-configuration.png){: style="display: block; margin: 0 auto;" }

Properties can be set for:

* **Catalog**. The properties apply universally across multiple categories or to all products in the catalog. 
* **Category**. The properties apply to attributes specific to products within a particular category.
* **Product**. The properties are unique to individual items and not used frequently for filtering (e.g., a specific product model).
* **Variation**. The properties apply to different versions of a product, like color, or pack size.

For demonstration purposes, we are going to add the following properties:

<table border="1" style="border-collapse: collapse; width: 100%;">
    <tr>
        <th>Level</th>
        <th>Property Type</th>
        <th>Properties</th>
    </tr>
    <!-- Catalog Level -->
    <tr>
        <td rowspan="4" style="border-right: none; border-bottom: none;">Catalog</td>
        <td>Catalog Properties</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Category Properties</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Product Properties</td>
        <td>Brand, Material, Size</td>
    </tr>
    <tr style="border-bottom: 2px solid black;">
        <td>Variation Properties</td>
        <td>-</td>
    </tr>
    <!-- Anesthetics Category Level -->
    <tr>
        <td rowspan="3" style="border-right: none; border-bottom: none;">Anesthetics category</td>
        <td>Category Properties</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Product Properties</td>
        <td>Brand (inherited), Material (inherited), Size (inherited), Date of preparation, Physical state</td>
    </tr>
    <tr style="border-bottom: 2px solid black;">
        <td>Product Variation Properties</td>
        <td>-</td>
    </tr>
    <!-- Burs and Diamonds Category Level -->
    <tr>
        <td rowspan="3" style="border-right: none; border-bottom: none;">Burs and diamonds category</td>
        <td>Category Properties</td>
        <td>Shape</td>
    </tr>
    <tr>
        <td>Product Properties</td>
        <td>-</td>
    </tr>
    <tr style="border-bottom: 2px solid black;">
        <td>Variation Properties</td>
        <td>-</td>
    </tr>
    <!-- Crown and Bridge Materials Category Level -->
    <tr>
        <td rowspan="3" style="border-right: none; border-bottom: none;">Crown and bridge materials category</td>
        <td>Category Properties</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Product Properties</td>
        <td>Length</td>
    </tr>
    <tr style="border-bottom: 2px solid black;">
        <td>Variation Properties</td>
        <td>-</td>
    </tr>
    <!-- Products Level -->
    <tr>
        <td rowspan="2" style="border-right: none;">Products</td>
        <td>Product Properties</td>
        <td>Brand (inherited), Material (inherited), Size (inherited), Date of preparation (inherited), Physical state (inherited)</td>
    </tr>
    <tr>
        <td>Variation Properties</td>
        <td>-</td>
    </tr>
</table>


### Configure properties for catalog

Let's add a **Brand** property at the catalog level:

1. Click **Catalog** in the main menu.
1. In the next blade, click the three dots to the left of the required catalog and select **Manage** from the dropdown list.  
1. In the next blade, click the **Properties** widget. 
1. In the next blade, click **Add property** in the toolbar.
1. In the next blade, select **Product property**.

    ![Add product property](media/add-property.png){: style="display: block; margin: 0 auto;" }

1. In the next blade, enter property name, switch the **Dictionary** option to on, and select **Short text**  [value type](#value-type-selection):

    ![Manage product property](media/manage-product-property.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar.
1. Click **Dictionary**, then click **Add** in the next blade toolbar to add brand options:

    ![Manage dictionary](media/manage-dictionary.png){: style="display: block; margin: 0 auto;" }

    Click **Save** in the toolbar to add the dictionary entry to the list. Continue to add options as required:

    ![Dictionary items](media/dictionary-items.png){: style="display: block; margin: 0 auto;" }

The property appears in the list. On the frontend, the **Brand** facet becomes collapsible and the properties are displayed as follows:

![Brand on frontend](media/brand-property-on-frontend.png){: style="display: block; margin: 0 auto;" }

Continue to add properties and their values according to the table above.

![Catalog properties](media/catalog-properties-added.png){: style="display: block; margin: 0 auto;" }


#### Value type selection

When adding product properties, you can select the following value types from the dropdown list:

| **Value type**   | **Description**                                                | **Example**                                   |
|------------------|----------------------------------------------------------------|-----------------------------------------------|
| Short text       | Single-line text, ideal for short descriptive values.          | Brand: Alpen, Premier                         |
| Long text        | Multi-line text, suitable for longer descriptions or notes.    | Product description: “High-quality stainless steel instruments…” |
| Decimal number   | Numerical value with decimals, used for precise measurements.  | Length: 100 mm                                |
| Date time        | Date and time entry, useful for events or production dates.    | Date of production: 2024-11-01 10:00          |
| Boolean          | True/false value, suitable for binary attributes.              | Requires assembly: false                      |
| Color            | Color value, selected from a color picker or entered as a code. | ![Color property](media/color-property.png)   |
| Integer          | Whole number, ideal for quantities or counts.                  | Pack size: 10                                 |
| Geo Point        | Geographical coordinates (latitude and longitude) for location-based data.| Store location: 40.7128° N, 74.0060° W  |
| Measure          | Preset [units of measure](managing-units-of-measure.md).       | Weight: 100 g                                 |
| HTML             | Property description in HTML format                            | Platform: ![Html property](media/html-property-platform.png)<br> Frontend: ![Html property](media/html-property-frontend.png)|

### Configure properties for category

Let's add a **Date of preparation** property to the **Anesthetics** category:

1. Click **Catalog** in the main menu.
1. In the next blade, select the required catalog.  
1. In the next blade, click the three dots to the left of the required category and select **Manage** from the dropdown list.  
1. In the next blade, click the **Properties** widget. 
1. In the next blade, click **Add property** in the toolbar.
1. In the next blade, select **Category property**.

    ![Add category property](media/add-category-property.png){: style="display: block; margin: 0 auto;" }

1. In the next blade, enter property name and select **Date time** value type from the dropdown list:

    ![Manage category property](media/manage-category-property.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar.

The property appears in the list. Continue to add properties according to the table above.


### Add properties to products

Now, we will add properties to the products:

1. In your catalog, select the product you want to add properties to (**OraVerse** in our example).
1. In the product details blade, click the **Properties** widget.
1. In the next blade, you fill in the properties you have added in the previous steps. From the dropdown lists, select the product's brand and its physical state. Enter date of preparation by clicking ![Calendar](media/calendar.png){: width="25"}:

    ![Adding properties to products](media/add-properties-to-product.png){: style="display: block; margin: 0 auto;" }

1. Click **OK** to save the changes.

The properties have been added to your product. Continue to add properties and their values to your products manually or use the instruction below to bulk add properties to products.

#### Bulk add properties to products

To add similar properties and property to a group of products:

1. Click **Catalog** in the main menu.
1. Select your catalog from the list of catalogs (**Dental Demo** in our example).
1. In the next blade, select the required category.
1. In the next blade, check (or bulk select) the products you want to add similar properties to.
1. Click **Bulk actions** in the toolbar.
1. In the next blade, click **Edit properties**.
1. In the next blade, click **Select properties**
1. In the next blade, add all or some previously added product properties.
1. Click **OK** to add the properties to the group of products.

    ![Bulk add properties](media/bulk-add-properties.png){: style="display: block; margin: 0 auto;" }

1. In the next blade, specify values for the selected properties, then click **OK**.

    ![Add property values](media/bulk-add-properties-to-product.png){: style="display: block; margin: 0 auto;" }

1. Click **Execute** in the previous blade.

The properties have been added to the selected products.

On the Frontend, they are displayed in the product cards:

![Product properties](media/product-properties.png){: style="display: block; margin: 0 auto;" }


## Configure facets

This section explains how to control which facets appear and how their values are displayed.

### Set up facets visibility

To set the visibility of facets:

1. Go to **Stores** --> **Your store (Dental Demo Store)** --> **Search configuration** widget.
1. In the next blade, click the **Facets** widget.
1. In the next blade, click the properties in the left column (available properties) to move them to the right column (properties visible on the Frontend):

    ![Facets visibility](media/facets-visibility.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar to save the changes.

The selected facets are now displayed on the Frontend:

![Facets](media/facets-frontend-view.png){: style="display: block; margin: 0 auto;" }

<br>
<br>

### Configure property aggregation type

Properties can be displayed as attributes or as a range:

<div class="grid cards" markdown>

-   __Attribute aggregation type__

    ---
    
    ![Attributes](media/facets-as-attributes.png){: style="display: block; margin: 0 auto;" }
    
    1. Click on the property you need to set the required view for.
    1. In the next blade, select **Attribute** from the dropdown.
    1. Select sorting method from the dropdown:

        * Name (ascending/descending).
        * Numeric (ascending/descending).
        * Priority.
        * Score.

    1. Enter the maximum number of aggregation values in search results.
    1. Add aggregation values allowed in search results:

        ![Configure attribute](media/attribute-display-type.png){: style="display: block; margin: 0 auto;" }

    1. Click **OK**, then **Save** to save your modifications.


-   __Range aggregation type__

    ---

    ![Range](media/facets-as-range.png){: style="display: block; margin: 0 auto;" }
    
    1. Click on the property you need to set the required view for.
    1. In the next blade, select **Range** from the dropdown.
    1. Add range bounds:
        
        ![Configure range](media/range-display-type.png){: style="display: block; margin: 0 auto;" }

    1. Click **OK**, then **Save** to save your modifications. 

</div>


Your modifications have been applied.  

### Define products' sorting order 

To define how products are ordered by default when customers browse categories or search:

1. To set the visibility of facets:
1. Go to **Stores** --> **Your store (Dental Demo Store)** --> **Search configuration** widget.
1. In the next blade, click **Sorting** widget.
1. In the next blade, you can:
    
    1. Configure the existing sorting options by dragging and dropping them. The first visible option is the default. You can sort options by name, number of items, score, or priority:


        <div class="grid cards" markdown>

        -   __Platform__

            ---
            
            ![Attributes](media/sorting-platform.png){: style="display: block; margin: 0 auto;" }


        -   __Frontend__

            ---

            ![Range](media/sorting-frontend.png){: style="display: block; margin: 0 auto;" }

        </div>


    1. Add new sorting options by clicking **Add** in the toolbar and configure the following in the next blade:

        ![Add new sorting option](media/add-sorting-option.png)

1. Save the modifications.

The sorting options appear on the Frontend.

## Set property priority

The priority of properties defines the order in which they are displayed on the Frontend. For example, to set the priority of fabrics for a men’s hat:

1. Open **Men's Scholarship Hat** in the Catalog.
1. In the product description blade, click the **Properties** widget.
1. In the next blade, click ![Pencil](media/pencil.png){: width="25" } next to the **Fabric** property.
1. In the next blade, click **Dictionary**.
1. In the next blade, choose a dictionary value.
1. In the next blade, enter its priority.
1. Repeat steps 5-6 for the remaining values.
1. Click **Save** in the toolbar.

![Setting up priority](media/setting-property-priority.png){: style="display: block; margin: 0 auto;" }

The priorities have been applied, and the values are displayed on the Frontend in the specified order:
![Property priority](media/property-priority-frontend.png){: style="display: block; margin: 0 auto;" }

## Normalize facets

Sometimes, different properties represent the same information but are written in various ways. For example, a product's country of origin might be listed as US, USA, or Made in USA:

![Multiple options](media/pre-normalized-facets.png){: style="display: block; margin: 0 auto;" }

To improve product filtering, users can merge multiple values into one:

=== "from the Stores module"

    1. In the main menu, click **Stores**.
    1. In the next blade, click the three dots to the left of the required store and select **Manage** from the dropdown list.  
    1. In the next blade, click the **Aggregation properties** widget. 
    1. In the next blade, select the **Country of origin** property.
    1. In the next blade, click **Value mapping** in the toolbar. 
    1. In the next blade, click **Add** in the toolbar.

        ![Start normalization](media/start-normalization.png){: style="display: block; margin: 0 auto;" }

    1. In the next blade, add all the available synonyms to the **USA** by clicking **Add** in the toolbar:

        ![Add synonyms](media/adding-synonyms.png){: style="display: block; margin: 0 auto;" }

    1. Click **OK**, then **Save** in the previous blade to save the changes.
    1. [Rebuild index](../search/managing-search.md#build-search-index).


=== "from Search Index"

    1. In the main menu, click **Search index**.
    1. In the next blade, click the three dots to the left of the **Product** item and select **Value mapping** from the dropdown list.  
    1. In the next blade, select the item to map values for (**Country of origin** in our case). 
    1. In the next blade, click **Add** in the toolbar.

        ![Start normalization in Search Index](media/start-normalization-search-index.png){: style="display: block; margin: 0 auto;" }

    1. In the next blade, add all the available synonyms to the **USA** by clicking **Add** in the toolbar:

        ![Add synonyms](media/adding-synonyms.png){: style="display: block; margin: 0 auto;" }

    1. Click **OK**, then **Save** in the previous blade to save the changes.
    1. [Rebuild index](../search/managing-search.md#build-search-index).

Now, the **Country of origin** facet shows only **USA**, which includes all the other synonym options:

![Normalized facets](media/normalized-facets.png){: style="display: block; margin: 0 auto;" }

## Group properties

Numerous properties can be organized into groups for enhanced readability.

<div class="grid cards" markdown>

-   __Ungrouped properties__

    ---
    
    ![Ungrouped](media/property-groups-ungrouped.png){: style="display: block; margin: 0 auto;" }

-   __Grouped properties__

    ---

    ![Grouped](media/property-groups-grouped.png){: style="display: block; margin: 0 auto;" }

</div>


Organizing properties into groups includes the following steps:

1. [Creating property group.](#creating-property-groups)
1. [Assigning groups to properties.](#assign-property-group-to-properties)

### Creating property groups

To create a property group:

1. Open **Catalog** in the main menu.
1. In the next blade find the required catalog and click the three dots to the left of its name to open the dropdown menu.
1. In the dropdown, select **Manage**.
1. In the next blade, click the **Property groups** widget.
1. In the next blade, click **Add** in the toolbar, then fill in the following fields:

    ![Add new property group](media/add-property-group.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar to save the changes.

The new property group has been added.


### Assign property group to properties

To assign a new property group to the product properties:

1. Open **Catalog** in the main menu.
1. In the next blade, select the required catalog.
1. In the next blade(s), select the required product.
1. In the next blade, click the **Properties** widget.
1. In the next blade, select the property to assign property group to, then click ![Pencil](media/pencil.png){: width="25"}.
1. In the next blade, select a group from the dropdown:

    ![Select a property group](media/select-property-group.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar to save the changes.

The grouped properties appear on the frontend. The ungrouped properties are added to the **Other** group. 


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../seasonal-catalogs-digital-line-sheets">← Seasonal catalogs and digital line sheets</a>
    <a href="../configuring-barcode-scanner-search">Configuring barcode scanner search →</a>
</div>