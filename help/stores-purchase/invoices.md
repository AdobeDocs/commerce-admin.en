---
title: Invoices
description: Learn how to create and print invoices to support order processing and customer service operations.
exl-id: 6141b182-1467-4416-a07f-864333318428
feature: Invoices, Admin Workspace
TQID: 'https://experienceleague.adobe.com/EGRiNGxTpww0k17-XeVPyrR5h1WDSZnseov8L-Yej-w'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 591c578b-908e-5b79-a9d3-931dfe60c24c
    internal-label: Invoices
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Invoices

An invoice is a record of payment for an order. An invoice normally has **Paid** status but can be created with **Pending** status and updated to **Paid** when payment capture or receipt is confirmed. Multiple invoices can be [created](#create-an-invoice) for a single order, and each can include as many or as few of the purchased products that you specify. You can also create [print-ready PDF invoices](#print-invoices) as sales documents for your customers.

On the _Admin_ sidebar, go to **[!UICONTROL Sales]** > **[!UICONTROL Invoices]** to open the _Invoices_ grid and access your created invoices.

![Invoices grid](./assets/invoices.png){width="700" zoomable="yes"}

## Column descriptions

|Column|Description|
|--- |--- |
|[!UICONTROL Select]|Select the checkboxes for the quotes to be subject to an action, or use the selection control in the column header. Options: `Select All` / `Deselect All`|
|[!UICONTROL Invoice]|A unique numeric identifier that is assigned when an invoice is submitted from the Admin. When viewing the invoice detail, this number appears at the top of the page, instead of the quote name.|
|[!UICONTROL Invoice Date]|The date and time the administrator first submitted the invoice.|
|[!UICONTROL Order#]|A unique numeric identifier that is assigned when an order is placed by a buyer. When viewing the invoice details, this number appears as a link in the Order & Account Information block.|
|[!UICONTROL Order Date]|The date and time the customer first successfully placed an order.|
|[!UICONTROL Bill-to Name]|The name of the person who is responsible to pay for the order.|
|[!UICONTROL Status]|Indicates the current state of an invoice. The status can be changed only by action on the part of either the buyer or seller.|
|[!UICONTROL Grand Total (Base)]|The total price of products to be purchased. The total amount appears in the base currency of the website and in the currency of the storefront.|
|[!UICONTROL Grand Total (purchase)]|The grand total of products purchased in the order. The total amount appears in the base currency of the website and in the currency of the storefront.|
|[!UICONTROL Purchased From]|The website/store/store view from which the invoice was created.|
|[!UICONTROL Billing Address]|The billing address of the customer who placed the order.|
|[!UICONTROL Shipping Address]|The address where the order is to be shipped.|
|[!UICONTROL Customer Name]|The first and last name of the customer receiving the invoice.|
|[!UICONTROL Email]|The email address of the customer receiving the invoice.|
|[!UICONTROL Customer Group]|The customer group assigned to customer receiving the invoice.|
|[!UICONTROL Payment Method]|The method of payment to be used for the payment.|
|[!UICONTROL Shipping Information]|The method to be used to ship the order.|
|[!UICONTROL Subtotal]|The order subtotal, without shipping and handling, and tax.|
|[!UICONTROL Shipping and Handling]|The amount charged for shipping and handling.|
|[!UICONTROL Action]|**[!UICONTROL View]** - opens the invoice in edit mode.|

{style="table-layout:auto"}

## Create an invoice

Creating an invoice registers the invoiced quantities and totals for an order. An unpaid `Pending` invoice can be canceled before payment is recorded; a `Paid` invoice requires the appropriate refund workflow instead. A new invoice page looks similar to a completed order, with some additional fields. Every activity that is related to an order is noted in the Comments section of the invoice.

Normally, orders are invoiced and captured when the shipping process starts. If the method of payment is a purchase order, or if the [payment action](../configuration-reference/sales/payment-methods.md#payment-actions) is set to `Authorize and Capture`, the order is invoiced and payment is captured during checkout. You can generate an invoice with a packing slip, and also print shipping labels from your carrier account. A single order can be divided into partial shipments, which are invoiced separately, if necessary.

When the state of new orders is set to `Processing`, the option to _Automatically Invoice All Items_ becomes available in the configuration. Some credit card payment methods complete the invoicing step as part of the process when the [payment action](../configuration-reference/sales/payment-methods.md#payment-actions) is set to `Authorize and Capture`. In such a case, the Invoice button does not appear, and the order is ready to ship.

>[!NOTE]
>
>Invoices are not created automatically for orders placed by using `Gift Card`, `Store Credit`, `Reward Points`, or other offline payment methods.

An invoice for the order must be generated before it can be printed. To view or print the PDF, first download and install a PDF reader such as [Adobe Acrobat Reader](https://www.adobe.com/acrobat/pdf-reader.html "Get Adobe Reader").

**_To invoice an order:_**

1. On the _Admin_ sidebar, go to **[!UICONTROL Sales]** > **[!UICONTROL Orders]**.

1. Find the sales order with the status of `Processing` in the grid. Then, do the following:

1. In the _Action_ column, click **[!UICONTROL View]**.

1. In the header of the sales order, choose the **[!UICONTROL Invoice]** option.

   >[!NOTE]
   >
   >The _[!UICONTROL Invoice]_ option does not appear when the [payment action](../configuration-reference/sales/payment-methods.md#payment-actions) for your specific [payment method](../configuration-reference/sales/payment-methods.md) is set to `Authorize and Capture`, which auto-generates an invoice. This is also the case if the order is placed and the payment action for your payment method is set to `Authorize` and the order is invoiced.

   ![Invoice Sales Order](./assets/invoice-sales-order.png){width="700" zoomable="yes"}

   The new invoice page looks similar to a completed order page, with additional fields that can be edited.

1. If the items are ready to ship, generate a packing slip for the shipment at the same time that you create the invoice:

   - In the _Shipping Information_ section, click the **[!UICONTROL Create Shipment]** checkbox to select it.

      The shipment record is created at the same time that the invoice is generated.

   - Include a tracking number:

      - Click **[!UICONTROL Add Tracking Number]**.
      - Enter the tracking information: _[!UICONTROL Carrier]_, _[!UICONTROL Title]_, and _[!UICONTROL Number]_

      ![Create a Fedex shipment](./assets/invoice-create-shipment-fedex.png){width="600" zoomable="yes"}

   - Optionally, generate a partial invoice:

      - In the _Items to Invoice_ section, update the **[!UICONTROL Qty to Invoice]** column to include only specific items on the invoice.
      - Then, click **[!UICONTROL Update Qty's]**.

        ![Items to Invoice](./assets/invoice-items-to-invoice.png){width="600" zoomable="yes"}

1. If an online payment method was used for the order, set **[!UICONTROL Amount]** to the appropriate option.

1. To notify customers by email when the invoice is generated, do the following:

   - Select the **[!UICONTROL Email Copy of Invoice]** checkbox.

   - Enter any **[!UICONTROL Invoice Comments]**. To include the comments in the notification email, mark the **[!UICONTROL Append Comments]** checkbox.

1. When complete, click **[!UICONTROL Submit Invoice]** at the bottom of the page.

   **_Online payment method:_**

   ![Submit Invoice - online payment method](./assets/invoice-submit-invoice-capture-online.png){width="600" zoomable="yes"}

   **_Offline payment method:_**

   ![Submit Invoice - offline payment method)](./assets/invoice-submit-invoice.png){width="600" zoomable="yes"}

   The invoice status depends on the selected payment action. A `Paid` invoice does not necessarily mean that the order is `Complete`: an unshipped physical order remains `Processing` until its remaining fulfillment requirements are met.

   ![Completed invoice summary](./assets/invoice-complete.png){width="600" zoomable="yes"}

## Print invoices

Invoices can be printed individually or as a batch. However, before an invoice can be printed, it must first be generated for the order. You can upload a high-resolution logo for a print-ready PDF invoice, and include the [Order ID](../stores-purchase/sales-documents.md#add-reference-ids) in the header. To customize the invoice template with your logo and address, see [PDF Logo Requirements](../stores-purchase/sales-documents.md#image-formats).

>[!NOTE]
>
>To view or print the PDF, you must have a PDF reader. You can download [Adobe Reader](https://www.adobe.com/acrobat/pdf-reader.html "Get Adobe Reader") at no charge.

### Print a single invoice

1. On the _Admin_ sidebar, go to **[!UICONTROL Sales]** > **[!UICONTROL Invoices]**.

1. In the _[!UICONTROL Invoices]_ grid, locate the invoice and click **[!UICONTROL View]** in the _Action_ column.

1. At the top of the invoice, click **[!UICONTROL Print]** to generate a PDF of the invoice.

1. Save the generated PDF to a file or print it.

### Print multiple invoices

1. On the _Admin_ sidebar, go to **[!UICONTROL Sales]** > **[!UICONTROL Invoices]**.

1. In the _[!UICONTROL Invoices]_ grid, select the checkbox for each invoice to be printed.

1. Set the **[!UICONTROL Actions]** control to `PDF Invoices`.

   ![Print multiple invoices](./assets/invoices-print-batch.png){width="600" zoomable="yes"}

The invoices are saved in a single PDF file that can be sent to a printer or saved.

## Custom capture amounts

[!BADGE SaaS only]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce as a Cloud Service projects only (Adobe-managed SaaS infrastructure)."}

To provide merchants with greater flexibility for partial captures and specialized payment scenarios, the Invoice API supports custom capture amounts using extension attributes.

You can make REST calls to capture a custom amount when creating an invoice. Use the [`POST /V1/order/{orderId}/invoice`](https://developer.adobe.com/commerce/webapi/reference/rest/saas) REST endpoint and specify the custom amount in the `arguments.extension_attributes.custom_capture_amount` field of the payload.

>[!NOTE]
>
>Contact your support representative to enable this feature.
>
>Due to legal restrictions, the custom capture amount is only available in the North American (NA) region and other regions where payment overcapture is permitted.

## Deferred invoice payment

[!BADGE SaaS only]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce as a Cloud Service projects only (Adobe-managed SaaS infrastructure)."}

Deferred invoice payment separates invoicing from payment collection. For example, you can issue an invoice for a bank transfer and record the payment after the funds arrive. This workflow uses the REST API in Adobe Commerce as a Cloud Service; it does not add an Admin control.

For eligible online payment methods, the Admin already supports **[!UICONTROL Not Capture]** when creating an invoice and **[!UICONTROL Capture]** later. See [Payment actions in the Admin](../customers/refunds-customer-account.md#payment-actions-in-the-admin). The API workflow described here does not add equivalent deferred-payment or receipt-recording controls for offline or noncapturable OOPE methods.

Deferral itself does not require a separate tenant opt-in. The support-enablement and regional restrictions in [Custom capture amounts](#custom-capture-amounts) apply to `custom_capture_amount`, not to `deferred_payment`.

### Create an unpaid invoice

Use `POST /V1/order/{orderId}/invoice` with the optional Boolean `arguments.extension_attributes.deferred_payment` set to `true`. Replace `{orderId}` with the order ID. The following request body defers payment even though `capture` is `true`:

```json
{
  "capture": true,
  "arguments": {
    "extension_attributes": {
      "deferred_payment": true
    }
  }
}
```

The response is the numeric invoice ID, not an invoice object. Use `GET /V1/invoices/{invoiceId}` to inspect the invoice and use the same ID for the subsequent capture request.

To invoice only part of an order, optionally include `items` in the creation request. For example, the following body defers payment for two units of order item `154`:

```json
{
  "items": [
    {
      "order_item_id": 154,
      "qty": 2
    }
  ],
  "arguments": {
    "extension_attributes": {
      "deferred_payment": true
    }
  }
}
```

Replace `154` with an eligible order item ID, not an invoice item ID. Omitting `items` invoices the remaining invoiceable quantities.

For an invoice with a positive outstanding balance, Commerce registers the invoiced quantities and totals but does not record payment or capture funds. The invoice remains `Pending` (the internal `OPEN` state) until payment is recorded. Zero-value invoices and invoices whose payment is already covered retain their existing payment behavior.

Setting `deferred_payment` to `true` takes precedence over `capture`. Omitting `deferred_payment` or setting it to `false` preserves ordinary invoice creation. Out-of-process payment (OOPE) methods support deferred creation whether their `can_capture` capability is absent, `false`, or `true`.

You can also include `custom_capture_amount` alongside `deferred_payment` in `arguments.extension_attributes`. The [custom capture amount](#custom-capture-amounts) enablement and regional restrictions still apply. The custom amount replaces the invoice grand total and base grand total; it does not change item quantities or the subtotal. Subsequent invoices use the ordinary remaining-item calculation and do not automatically reconcile a difference introduced by a custom total.

### Record payment for a pending invoice

Use `POST /V1/invoices/{invoiceId}/capture`, replacing `{invoiceId}` with the numeric invoice ID returned at creation. Do not send an amount. The behavior depends on the payment method:

|Payment method|Behavior|
|---|---|
|Capture-capable payment methods, including capture-capable out-of-process methods|Commerce uses the existing provider capture flow.|
|Registered out-of-process payment methods without effective capture capability|Commerce records receipt of money already collected outside Commerce. It does not contact a payment provider.|
|Built-in offline methods without capture capability: Check / Money Order (`checkmo`), Bank Transfer (`banktransfer`), Cash on Delivery (`cashondelivery`), and Purchase Order (`purchaseorder`)|Commerce records receipt of money already collected outside Commerce. It does not contact a payment provider.|

{style="table-layout:auto"}

For external receipt recording, confirm that you have collected the entire invoice amount before making this request. A successful request returns the Boolean `true`, changes the invoice from `Pending` to `Paid`, and updates invoice, order, and payment accounting and history. It does not create an online capture transaction or increase online-capture totals.

Equivalent existing `Pending` invoices can also qualify for external receipt recording; they do not have to have been created with `deferred_payment`. This behavior does not repair historical totals.

>[!IMPORTANT]
>
>External receipt recording does not collect money. It settles the whole invoice and does not support partial payment within one invoice. Invoicing only part of an order is a separate operation.

External receipt recording rejects duplicate settlement and ineligible invoices, including paid, canceled, zero-value, and over-balance invoices. This protection does not make the capture endpoint universally idempotent or change the existing behavior of repeated provider capture requests. A failed provider capture does not fall back to external receipt recording.

### Cancel an unpaid pending invoice

To cancel an eligible unpaid `Pending` invoice, open it in the Admin and use the existing **[!UICONTROL Cancel]** action. Canceling reverses the invoice's registered quantities and totals so that you can invoice those quantities again. It does not record payment.

Canceling an invoice is different from voiding a payment or canceling the order. Do not use this workflow for a `Paid` invoice.
