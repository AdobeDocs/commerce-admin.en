---
title: Coupon codes
description: Learn how to use coupons codes with cart price rules to apply a discount when a set of conditions is met.
exl-id: 4f2e6203-0de2-44eb-a5f7-edd7b5f714d1
feature: Merchandising, Price Rules, Shopping Cart
TQID: 'https://experienceleague.adobe.com/axmELQfcYT3VH7GBKMh-Z3xdN1v6eROpIp9FDYb6zBg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Coupon codes

Coupons codes are used with [cart price rules](price-rules-cart.md) to apply a discount when a set of conditions is met. For example, a coupon code can be created for a specific customer group, or for anyone who makes a purchase over a certain amount. To apply the coupon to a purchase, the customer can enter the coupon code in the cart, or possibly at the cash register of your _brick and mortar_ store. Here are a few ways that you can use coupons in your store:

- Email coupons to customers
- Produce printed coupons
- Create in-store coupons for mobile users

Coupon codes can be sent by email, or included in newsletters, catalogs, and advertisements. The list of coupon codes can be exported and sent to a commercial printer. You can also create in-store coupons with a quick response code that shoppers can scan with their smart phones. The QR code can link to a page on your site with more information about the promotion.

As of Commerce 2.4.7, shoppers can apply multiple coupons to a cart. Merchants can also apply multiple coupons using shopping assistance.

>[!NOTE]
>
>Cart price rules that have the same priority do not result in a combined discount. Each rule (coupon) is applied to matching products separately, one-by-one, according to the cart price rule ID in the database. To control the order in which discounts are applied, Adobe recommends setting a different priority for each added cart price rule.

## Configure coupon codes

>[!BEGINSHADEBOX]

By default, Commerce supports two methods for creating coupon codes:

1. Creating a single specific coupon code
1. Generating multiple _random_ coupon codes

If you already have a list of coupon codes that you want to import and associate with a cart price rule, you should consider using an extension from the [Commerce Marketplace](https://marketplace.magento.com/).

>[!ENDSHADEBOX]

The length and format of automatically generated coupon codes is controlled by the configuration. The characters can be set to all numbers, all letters, or a combination. You can insert a dash at set intervals to make it easy to read, and add a prefix and suffix to associate the code with a specific campaign or initiative.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.

1. In the left panel, expand **[!UICONTROL Customers]** and choose **[!UICONTROL Promotions]**.

   ![Customers configuration - auto-generated specific coupon codes](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Expand the **[!UICONTROL Auto Generated Specific Coupon Codes]** section.

   ![Customers configuration - auto-generated specific coupon codes](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Enter the **[!UICONTROL Code Length]**, including prefix, suffix, and separators.

1. Set the **[!UICONTROL Code Format]** to one of the following:

   - `Alphanumeric`
   - `Alphabetical`
   - `Numeric`

1. For **[!UICONTROL Code Prefix]**, enter the value that you want to appear at the beginning of all coupon codes.

1. For **[!UICONTROL Code Suffix]**, enter the value that you want to appear at the end of all coupon codes.

1. For **[!UICONTROL Dash Every X Characters]**, enter the number of characters between each dash.

   Coupon codes with different dash patterns are considered to be different codes, even if the numbers are the same.

1. When complete, click **[!UICONTROL Save Config]**.

## Create coupons

>[!NOTE]
>
>[!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."} Before you create coupons, use the `bin/magento cron:run` command to verify that cron is running. See [Run cron from the command line](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#run-cron-from-the-command-line) in the _Configuration Guide_ for more information.

### Method 1: Create a specific coupon

1. Follow the instructions to create a [cart price rule](price-rules-cart.md).

1. In the **[!UICONTROL Rule Information]** section, set **[!UICONTROL Coupon]** to `Specific Coupon`.

1. Enter a **[!UICONTROL Coupon Code]** to be used with the promotion.

   The format of the code (numeric, alphanumeric, or alphabetical) is determined by the [configuration](#configure-coupon-codes).

1. To limit the number of times the coupon can be used, do the following:

   - Enter the number of **[!UICONTROL Uses per Coupon]**.
   - Enter the number of **[!UICONTROL Uses per Customer]**.

   For unlimited use, leave these fields blank.

   ![Cart price rule - coupon information](./assets/coupon-info.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >If there is simultaneous use of the same coupon by multiple customers at the same time, it is possible that the usage limit that is set could be exceeded due to delayed coupon processing.

1. To make the coupon valid for a time period, do the following:

   - ![Magento Open Source](../assets/open-source.svg) (Magento Open Source only) Complete the **From** and **To** dates. To select the date, click the **Calendar** (![Calendar icon](../assets/icon-calendar.png)) icon next to each field. If you leave the date range empty, the rule does not expire.

   - ![Adobe Commerce](../assets/adobe-logo.svg) (Adobe Commerce only) Do one of the following:

      **Option 1:** Schedule a new update

      - Click **[!UICONTROL Schedule New Update]** in the upper-right corner of the page.

        ![Schedule Update](./assets/coupon-schedule-new-update.png){width="600" zoomable="yes"}

      - Enter the **[!UICONTROL Update Name]** and **[!UICONTROL Description]**.

      - Choose the **Start Date** and **[!UICONTROL End Date]** from the Calendar ( ![Calendar icon](../assets/icon-calendar.png) ). If you leave the date range empty, the rule does not expire.

      - When complete, click **[!UICONTROL Save]**.

        ![Cart price rule - scheduled change](./assets/coupon-scheduled-change.png){width="600" zoomable="yes"}

      **Option 2:** Assign to an existing update:

      - Select **[!UICONTROL Assign to Another Update]**.

      - Find the update in the list, and click **[!UICONTROL Select]**.

1. Complete the [cart price rule](price-rules-cart.md) as needed.

### Method 2: Generate a batch of coupons

The generation of discount coupons is an asynchronous operation, which executes in the background so that you can continue working in the Admin without waiting for the operation to finish. The system displays a message when the task is complete.

1. Follow the instructions to create a [cart price rule](price-rules-cart.md).

1. Under **[!UICONTROL Coupon Code]**, select the **[!UICONTROL Use Auto Generation]** checkbox.

1. To limit the number of times each customer can use the coupon, enter the number of **[!UICONTROL Uses per Customer]**.

   ![Cart price rule - generate auto-numbered coupons](./assets/coupon-auto.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >If there is simultaneous use of the same coupon by multiple customers at the same time, it is possible that the usage limit that is set could be exceeded due to delayed coupon processing.

1. Scroll down and expand ![Expansion selector](../assets/icon-display-expand.png) the **[!UICONTROL Manage Coupon Codes]** section and do the following:

   ![Cart price rule - manage coupon codes](./assets/manage-coupon-codes.png){width="600" zoomable="yes"}

   - For **[!UICONTROL Coupons Qty]**, enter the number of coupons that you want to generate.

   - Enter the **[!UICONTROL Code Length]**, not including the prefix, suffix, or separators.

   - Set the **[!UICONTROL Code Format]** to one of the following:

      - `Alphanumeric`
      - `Alphabetical`
      - `Numeric`

   - (Optional) Enter a **[!UICONTROL Code Prefix]** to be added to the beginning of the code.

   - (Optional) Enter a **[!UICONTROL Code Suffix]** to be added to the end of the code.

   - (Optional) For **[!UICONTROL Dash Every X Characters]**, enter the number of characters between each dash. For example, if the code is 12 characters long, and there is a dash every four characters, it looks like `xxxx-xxxx-xxxx`. Dashes make codes easier to read and enter.

1. When complete, click **[!UICONTROL Generate]**.

   The system displays `Message is added to queue, wait to get your coupons soon`.

   After the cron job completes, the list of generated codes is displayed.

   | Field       | Description |
   |-------------|-------------|
   | [!UICONTROL Coupon Code] | A unique code of coupon that was created and can be used for receiving special conditions. |
   | [!UICONTROL Created]     | The date when the coupon code was created.|
   | [!UICONTROL Used]        | Indicates if the coupon was used. |
   | [!UICONTROL Times Used]  | Indicates how many times that the coupon code was used. |

   {style="table-layout:auto"}

You can export coupon codes to a CSV or Excel XML file by selecting the file format and clicking **[!UICONTROL Export]**.

To delete coupon codes, select one or more codes from the list. Select `Delete` from the **[!UICONTROL Actions]**  selector, and then click **[!UICONTROL Submit]**.

### Method 3: Custom coupon codes

[!BADGE SaaS only]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce as a Cloud Service and Adobe Commerce Optimizer projects only (Adobe-managed SaaS infrastructure)."}

After creating a [cart price rule](price-rules-cart.md), you can manually add custom coupon codes to the rule.

1. On the _Admin_ sidebar, go to **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_ > **[!UICONTROL Cart Price Rules]** and select the rule you want to add custom coupon codes to.

1. Expand the **[!UICONTROL Manage Coupon Codes]** section, and click **[!UICONTROL Add Custom Coupon]**.

   The grid includes an **[!UICONTROL Expiration]** column that shows each coupon's expiration date in the store time zone. You can filter and sort the grid by this column.

   ![custom coupon codes](./assets/custom-coupon-codes.png){width="600" zoomable="yes"}

1. In the **[!UICONTROL Add Custom Coupon]** dialog, enter the coupon code you want to use for the cart price rule.

1. (Optional) If **[!UICONTROL Use individual coupon expiration dates]** is turned on for the rule, use the _Calendar_ (![Calendar icon](../assets/icon-calendar.png)) to choose an **[!UICONTROL Expiration Date]** for the coupon. The date and time are in the store time zone. Leave the field empty for a coupon without its own expiration date.

1. Click **[!UICONTROL Save]**.

   ![add coupon codes](./assets/add-custom-coupon.png){width="600" zoomable="yes"}

1. Click **[!UICONTROL Save]** to update the cart price rule.

To delete custom coupon codes, select the codes to delete in the grid and then select **[!UICONTROL Delete]** from the **[!UICONTROL Actions]** selector.

To edit custom coupon codes, change their expiration dates, or see usage details, click **[!UICONTROL Edit]** in the **[!UICONTROL Actions]** column.

<InlineAlert variant="info" slots="text"/>

The main coupon code that belongs to the cart price rule cannot be edited or deleted.

![edit coupon codes](./assets/edit-coupon-code.png){width="600" zoomable="yes"}

When you export coupon codes, the file includes an `Expiration (UTC)` column with the expiration date of each coupon in UTC.

#### Coupon expiration dates

By default, all coupon codes of a cart price rule expire at the rule's **[!UICONTROL To]** date. To end individual custom coupon codes at different times (for example, a code for an email campaign that ends earlier than a code for social media), turn on **[!UICONTROL Use individual coupon expiration dates]** in the [rule settings](price-rules-cart-create.md#step-1-add-a-rule). This option is available for rules with **[!UICONTROL Coupon]** set to `Specific Coupon` and **[!UICONTROL Use Auto Generation]** turned off.

![Use individual coupon expiration dates](./assets/price-rule-cart-coupon-settings-ee.png){width="600" zoomable="yes"}

When the option is turned on:

- Each custom coupon code stops working at its own expiration date or at the rule's **[!UICONTROL To]** date, whichever comes first. An expiration date that is later than the rule's **[!UICONTROL To]** date has no effect.
- A coupon code without an expiration date follows the rule's **[!UICONTROL From]** and **[!UICONTROL To]** dates.
- Expiration dates in the past cannot be saved.
- The main coupon code of the rule does not have its own expiration date.

When the option is turned off (default), coupon expiration dates are stored but not enforced, and all coupon codes follow the rule's dates.

#### Bulk import custom coupon codes

If you have a list of pre-defined coupon codes, you can attach them to the cart price rule from a CSV file instead of adding each code individually. The CSV file can consist of a single column with the coupon codes, or include an optional expiration date for each code.

1. On the _Admin_ sidebar, go to **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_ > **[!UICONTROL Cart Price Rules]** and select the rule you want to import custom coupon codes into.

1. Expand the **[!UICONTROL Manage Coupon Codes]** section, and click **[!UICONTROL Import]**.

   >[!NOTE]
   >
   >The **[!UICONTROL Import]** button is available on saved cart price rules with **[!UICONTROL Coupon]** set to `Specific Coupon` and **[!UICONTROL Use Auto Generation]** turned off.

1. In the **[!UICONTROL Import Coupons]** dialog, click **[!UICONTROL Choose File]** and select the CSV file that contains the coupon codes you want to import.

   The CSV file must meet the following requirements:

   | Requirement | Value |
   |-------------|-------|
   | Maximum codes per file | 1,000 |
   | Maximum file size | 512 KB |
   | Maximum code length | 255 characters per code |
   | Duplicate codes | Not allowed within the same file |

   {style="table-layout:auto"}

   To set expiration dates, add a header row with a `code` column and an `expiration_date` column. A file with more than one column must include a header row. Other columns are ignored.

   | Column | Description |
   |--------|-------------|
   | `code` | Required. The coupon code. |
   | `expiration_date` | Optional. The expiration date in UTC, in the `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS` format. A date without a time expires at the end of that day (`23:59:59` UTC). Leave the value empty for a coupon without its own expiration date. |

   {style="table-layout:auto"}

   Example:

   ```csv
   code,expiration_date
   NEWSLETTER10,2027-04-15
   INFLUENCER10,2027-04-30 18:00:00
   VIP10,
   ```

   >[!NOTE]
   >
   >Expiration dates are enforced only when **[!UICONTROL Use individual coupon expiration dates]** is turned on for the rule. When the option is turned off, the dates are imported but not enforced, and the import result displays a notice. If the option is turned on, rows with a date in the past are not imported and are reported as invalid. Rows with an invalid date format are also not imported. Codes that already exist are skipped, and their expiration dates are not updated.

   After the file is selected, the dialog displays a **[!UICONTROL Preview]** that shows the number of codes ready to import and a sample of the first codes from the file.

   ![Import coupons dialog](./assets/import-custom-coupons.png){width="600" zoomable="yes"}

1. Click **[!UICONTROL Import]**. The dialog displays a summary with the number of codes queued for import and a list of any existing codes that were skipped.

   ![Import coupons result](./assets/import-coupons-result.png){width="600" zoomable="yes"}
 
To monitor the progress and detailed results of the import, click **[!UICONTROL View progress in Bulk Actions Log]**, or go to **[!UICONTROL System]** > _[!UICONTROL Action Log]_ > **[!UICONTROL Bulk Actions]**. Each import appears as a single entry in the **[!UICONTROL Bulk Actions]** and select an entry.

## Coupons report

The _Coupons_ report aggregates data from each coupon that is used during a specific date range. Because coupons are applied from the shopping cart, the report includes data from all redeemed coupons, regardless of [order status](../stores-purchase/order-status.md). As a result, the report might include both projected and actual totals. The report can be filtered for a specific store view, time period, order status, and cart price rule.

In the following example, the coupon code "H20" was used by two customers. One of the orders is invoiced, but the other is still _pending_. The projected Sales Subtotal, Sales Discount, and Sales Total columns show the aggregated amounts from both orders, but only the actual invoiced order appears in the Subtotal, Discount, and Total columns. Each row in the report represents a single coupon promotion.

![Coupons report](./assets/reports-coupons.png){width="600" zoomable="yes"}

### Run the report

1. On the _Admin_ sidebar, go to **[!UICONTROL Reports]** > _[!UICONTROL Sales]_ > **[!UICONTROL Coupons]**.

1. If you have multiple store views, set **[!DNL Store View]** in the upper-left corner to establish the scope of the report.

1. To refresh the sales [statistics](../getting-started/sales-reports.md#refresh-statistics) for the day, click the _Last Updated_ message at the top of the workspace.
   
   Next, click to select the **[!UICONTROL Coupons]** checkbox and click **[!UICONTROL Refresh]**.

   ![Coupons report - refresh statistics](./assets/reports-coupons-refresh-statistics.png){width="600" zoomable="yes"}

1. To filter the data, do the following:

   ![Coupon report - filters](./assets/reports-coupons-filters.png){width="600" zoomable="yes"}

   - Set **[!UICONTROL Date Used]** to one of the following:

      - `Order Created`
      - `Order Updated`

      The _Order Updated_ report is created in real time and does not require a refresh.

   - To define the time period covered by the report, set **[!UICONTROL Period]** to one of the following:

      - `Day`
      - `Month`
      - `Year`

   - To define the date range of the report, enter the **From** and **To** dates in M/D/YY format.

   - To print a report for a specific [order status](../stores-purchase/order-status.md), set **[!UICONTROL Order Status]** to `Specified` and choose the order status from the list.

   - To omit rows without data from the report, set **[!UICONTROL Empty Rows]** to `No`.

   - To define coupon activity included in the report, do one of the following:

      - To include all coupon activity from all price rules, set **[!UICONTROL Cart Price Rule]** to `Any`.
      - To include only activity related to a specific price rule, set **[!UICONTROL Cart Price Rule]** to `Specified` and select the cart price rule in the list.

1. When ready to run the report, click **[!UICONTROL Show Report]**.

   The report appears at the bottom of the page.

### Filter options

|Field|Description|
|--- |--- |
|[!UICONTROL Date Used] |Identifies the date field that is used as the basis of the report. Options:<br/>**[!UICONTROL Order Created]**: Generates the report based on the date that the order was placed by the customer. To ensure that the most current data is included, click the link in the message to refresh statistics. <br/>**[!UICONTROL Order Updated]**: Generates the report based on the date orders were last updated. This report uses real-time data and does not require statistics to be refreshed.|
|[!UICONTROL Period]|Determines the type of date range that is used for the report. Options: `Day` / `Month` / `Year`|
|[!UICONTROL From]|Indicates the first date in the range of order data that is included in the report.|
|[!UICONTROL To]|Indicates the last date in the range of order data that is included in the report.|
|[!UICONTROL Order Status]|Filters the report by order status. The report can be generated for all orders or can be limited to a specific order status. Options: <br/>**[!UICONTROL Any]**: Includes all orders regardless of status. <br/>**[!UICONTROL Specified]**: Includes only orders with the specified status. Canceled orders are not included in the report.|
|[!UICONTROL Empty Rows]|Determines if the report includes any rows of empty data that might be retrieved. Options: `Yes` / `No`|
|[!UICONTROL Cart Price Rules]|Determines which coupon promotions are included in the report. Options:<br/>**[!UICONTROL Any]**: Includes order information for any coupon promotion that was used during the specified date range.<br/>**[!UICONTROL Specified]**: Includes only order information for the selected coupon promotion during the specified date range.|

{style="table-layout:auto"}

### Report columns

|Column|Description|
|--- |--- |
|[!UICONTROL Interval]|Indicates the date range of coupon usage to be included in the report. The interval can be a specific day, month, or year, or range of dates. The interval date is formatted as in the following examples, according to the value set in **[!UICONTROL Period]** setting:<br/>`Day`: 6/21/19<br/>`Month`: 6/2019<br/>`Year`: 2019|
|[!UICONTROL Coupon Code]|The Discount Code that is entered by customers in the shopping cart to receive the discount.|
|[!UICONTROL Price Rule]|The name of the price rule that is associated with the coupon.|
|[!UICONTROL Uses]|The number of times the coupon has been used during the date range specified for the report.|
|[!UICONTROL Sales Subtotal]|The projected Subtotal from all orders that were placed with the coupon. <br/>The Sales Subtotal represents the aggregated Subtotal from all qualifying orders and includes `Pending` sales orders that are not yet invoiced.|
|[!UICONTROL Sales Discount]|The projected Discount amount from all orders that were placed with the coupon. <br/>The Discount represents the aggregated discount amount from all qualifying orders and includes `Pending` sales orders that are not yet invoiced.|
|[!UICONTROL Sales Total]|The projected Grand Total from all orders that were placed with the coupon. The Sales Total includes any shipping and handling fees, less the discount amount. <br/>The Sales Total represents the aggregated Grand Total amount from all qualifying orders and includes `Pending` sales orders that are not yet invoiced. The value includes the Subtotal plus Shipping and Handling, less the Discount, plus Tax. <br/> Calculated by: `((Subtotal + Shipping & Handling) - Discount) + Tax` |
|[!UICONTROL Subtotal]|The aggregated Subtotal from all invoiced orders that used the coupon.|
|[!UICONTROL Discount]|The aggregated Discount from all invoiced orders that used the coupon.|
|[!UICONTROL Total]|The aggregated Order Total from all invoiced orders that used the coupon.|

{style="table-layout:auto"}
