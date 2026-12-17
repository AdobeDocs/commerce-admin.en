---
title: '[!UICONTROL Customers] &gt; [!UICONTROL Wish List]'
description: Review the configurations settings on the [!UICONTROL Customers] &gt; [!UICONTROL Wish List] page of the Commerce Admin.
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>A wish list allows registered customers to create their own collections of products they want to buy in the future. Wish lists can be shared between customers.

## [!UICONTROL General Options]

![General Options](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

|Field|[Scope](../../getting-started/websites-stores-views.md#scope-settings)|Description|
|--- |--- |--- |
|[!UICONTROL Enabled]|Store View|Activates the wish list module for your store. Options: `Yes` / `No`|
|[!UICONTROL Show in Sidebar]|Store View|Specifies visibility of the wish lists in the sidebar. <br/>Options: `Yes` / `No`|
|[!UICONTROL Allow Out-of-Stock Products in Wish Lists]|Website|![Adobe Commerce](../../assets/adobe-logo.svg) (Adobe Commerce as a Cloud Service only) Determines whether shoppers can add out-of-stock products to wish lists. This setting affects wish list behavior only. It does not change catalog visibility or product salability. Options: `Yes` / `No`|
|[!UICONTROL Enable Multiple Wish Lists]|Store View|![Adobe Commerce](../../assets/adobe-logo.svg) (Adobe Commerce only) When set to `Yes`, allows customers to create and maintain multiple wish lists. Options: `Yes` / `No`|
|[!UICONTROL Number of Multiple Wish Lists]|Store View|![Adobe Commerce](../../assets/adobe-logo.svg) (Adobe Commerce only) If multiple wish lists are enabled, determines the maximum number of wish lists customers can have associated with their account.|

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![Share Options](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

|Field|[Scope](../../getting-started/websites-stores-views.md#scope-settings)|Description|
|--- |--- |--- |
|[!UICONTROL Email Sender]|Store View|Determines the store contact that appears as the sender of the message sent when a wish list is shared. Default contact: `General Contact`|
|[!UICONTROL Email Template]|Store View|Determines the email template that is used for the message sent when a wish list is shared. Default template: `Share Wishlist`|
|[!UICONTROL Max Emails Allowed to be Sent]|Store View|Determines the maximum number of emails that can be sent in a batch. Setting a maximum limit can help reduce the load on the server. The maximum number allowed is 10,000. Default value: `10`|
|[!UICONTROL Email Text Length Limit]|Store View|Determines the maximum number of characters that can be included in the message. The maximum number allowed is 10,000. Default value: `255`|

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![My Wish List Link](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

|Field|[Scope](../../getting-started/websites-stores-views.md#scope-settings)|Description|
|--- |--- |--- |
|[!UICONTROL Display Wish List Summary]|Website|Configures the display of the Wish List Summary in the customer account dashboard. Options: `Display number of items in wish list` / `Display item quantities`|

{style="table-layout:auto"}
