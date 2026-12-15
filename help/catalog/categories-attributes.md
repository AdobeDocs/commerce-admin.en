---
title: Category attributes
description: Create and manage category attributes in your catalog.
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
---

# Category attributes

Category attributes are additional fields used to describe categories in your catalog. For example, you can add fields for a category subtitle or summary. The store view configuration defines which attributes are available when you configure a category.

You can define a category attribute as one of the following types:

* `Text Field`—A single-line field for entering text, such as a subtitle.
* `Text Area`—A multiple-line field for entering longer text, such as a summary.
* `Yes/No`—A selection with predefined `Yes` and `No` values
* `Date`—A field for selecting or entering a date, indicating when an event occurs.

## Manage category attributes

The _[!UICONTROL Category Attributes]_ page shows the attributes that are available for categories.

![Category attributes grid](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

The grid contains the following information:

|Column|Description|
|--- |--- |
|[!UICONTROL ID]|The unique identifier assigned to the attribute.|
|[!UICONTROL Attribute Code]|The internal name used to identify the attribute.|
|[!UICONTROL Default Label]|The label that identifies the attribute.|
|[!UICONTROL Data Type]|The type of information that the attribute contains.|

{style="table-layout:auto"}

Use the [filter controls](../getting-started/admin-grid-controls.md) to find a category attribute in the grid. Use the **[!UICONTROL Select]** menu in the _[!UICONTROL Action]_ column to manage an attribute.

## Create a category attribute

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**.

1. In the upper-right corner, click **[!UICONTROL Add New Attribute]**.

   ![Category attribute properties](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. For **[!UICONTROL Default Label]**, enter a label that identifies the attribute.

1. Enter a unique **[!UICONTROL Attribute Code]**.

   The attribute code must use lowercase letters and numbers, with underscores allowed. The code must start with a letter and cannot contain spaces.

1. Set **[!UICONTROL Data Type]** to the type of information that the attribute contains.

   |Data type|Description|
   |--- |--- |
   |[!UICONTROL Text Field]|A single-line field for entering text.|
   |[!UICONTROL Text Area]|A multiple-line field for entering longer text.|
   |[!UICONTROL Yes/No]|A selection with predefined `Yes` and `No` values.|
   |[!UICONTROL Date]|A field for selecting or entering a date.|

   {style="table-layout:auto"}

1. Click **[!UICONTROL Save]**.
