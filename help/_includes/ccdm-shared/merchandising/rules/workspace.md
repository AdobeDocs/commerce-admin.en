<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.en/blob/main/help/_includes/ccdm-shared/merchandising/rules/workspace.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Merchandising Rules Workspace

The *Merchandising Rules* workspace lists the current selection of rules and their status, and provides access to tools you need to create and manage rules. You can scope rules to all [catalog views](https://experienceleague.adobe.com/en/docs/commerce/optimizer/setup/catalog-view) (global) or to a single catalog view. See [Select catalog view](#select-catalog-view) for how to filter by catalog view and create rules per catalog view. From the workspace you can:

- Search for rules
- View rule details
- Activate/deactivate rules
- Delete rules
- Access the rule editor

The workspace also includes **[search suppression rules](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules)**. Use the same rule management controls to edit, schedule, enable, or disable these rules. To configure query conditions and publish changes, see [Create and manage search suppression rules](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules). A preview is not shown for search suppression rules.

![Merchandising Rules Workspace](/help/assets/ccdm-shared/rules/rules-workspace.png)

## Manage the default category rule {#default-category-rule}

The **Default category rule** is a separate rule type from **Category rule** and **Default search rule**. It provides ranking and merchandising logic for all categories without a specific category rule. You can define a single default category rule; you do not need to select categories or an Adobe Commerce root category.

In the workspace, look for **Default category** in the **Conditions** column to identify the default category rule. Category-specific rules display **Category**, while the default search rule displays **Default**.

1. To create the rule, click **[!UICONTROL Create rule]** and select **Default category rule** under **[!UICONTROL Rule type & conditions]**. Follow [Create and manage a default category rule](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#default-category-rule).
1. To update the existing default, find the row marked **Default category** and select **More** (...) > **Edit**. Review its ranking, merchandising actions, and details, then click **Save and publish**.
1. After publishing, check category pages without a specific rule to verify the default behavior. Also check a category with its own rule to confirm that its existing merchandising remains unchanged.

A category-specific rule takes precedence over the default category rule. Only one rule applies to each category; the rules do not stack. For the fallback behavior, see [Default category rule](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/overview#default-category-rule).

## Show/hide columns

1. In the upper-right corner, click **Show/hide** ![Column selector](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) columns.

1. In the menu, do either of the following:

   - To show a hidden column, click any column name without a check mark.
   - To hide a visible column, click any column name with a check mark.

## Filter rules by status

1. If your store has many rules, you can filter the rules by status to shorten the list. By default, the Rules list displays all rules.

1. To list only rules with a specific status setting, set **Status** to one of the following:

   - All
   - Active
   - Inactive
   - Scheduled
   - Draft

   You also can filter by **Conditions**, **Start date**, **End date**, and **Last updated**.

## View details

The details panel shows the rule name, status, conditions and events, start and end date, description, and date last edited. Rules can be enabled, edited, and deleted from the details panel.

1. On the *Merchandising rules* workspace, find the rule in the grid that you want to view and click the (![More selector](/help/assets/ccdm-shared/recommendations/btn-more.png)) icon.

   You can do any of the following from the menu:

   - Edit Rule
   - Delete Rule
   - Enable/Disable Rule

## Enable or disable a rule {#enable-disable-rule}

1. Find the rule in the *Merchandising Rules* workspace.
1. Open the **More** (...) menu and select **Enable Rule** or **Disable Rule**. You can also use the **Enabled** control in the details panel.
1. Confirm the updated status. An enabled rule with a future start date remains scheduled until that date.

For a **search suppression rule**, disabling the rule stops that rule from blocking matching queries without deleting its conditions. Other active suppression rules can still block those queries. To change the rule's conditions or dates, select **Edit**, review the changes, and click **Save and publish**.

## Column descriptions

| Column | Description |
|--- |--- |
| Name | The name of the rule. |
| Conditions | Identifies the rule type: **Default category**, **Category**, **Search**, **Default** (default search rule), or **Suppression** (search suppression rule). |
| Last Updated | The date that the rule was last updated. |
| Start date | The start date of a scheduled rule. |
| End date | The end date of a scheduled rule. |
| Status | The color-coded status indicates the current state of the rule. Use the Status control above the grid to filter rules by status. Values:<br />All status  - Displays all rules regardless of status.<br />Active (blue) - Displays only active rules.<br />Scheduled (Orange) - displays only scheduled rules.<br />Inactive (gray) - displays only inactive rules. |

## Controls

| Control | Description |
|--- |--- |
| Add rule | Opens the [rule editor](add.md). |
| Catalog view | Filters the table to rules that apply to the selected catalog view. Also sets the scope when you [create a rule](add.md). Options: *All views* or a specific [catalog view](https://experienceleague.adobe.com/en/docs/commerce/optimizer/setup/catalog-view). See [Select catalog view](#select-catalog-view). |
| Status | Filters the list of rules by status. Options: All, Active, Inactive, Scheduled |
| ![Column selector](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) | Specifies the columns that visible in the grid. Options: Last updated, Start date, End date, Status |
| Search | Searches for a rule by full name or partial match. |
| ![More selector](/help/assets/ccdm-shared/recommendations/btn-more.png) | Displays a menu of more actions that can be applied to the selected rule. Options: Edit, View details, Delete |

## Rule details

| Field | Description |
|--- |--- |
| Status | The current status of the rule. |
| Conditions | The search query that describes the conditions associated with the rule. |
| Start Date | The date the rule goes into effect, if scheduled. |
| End Date | The date the rule expires, if scheduled. |
| Description | A brief description of the rule. |
| Last updated | The date and time the rule was last updated. |
| Enabled | A control that changes the status of the rule. Options: Enabled / Disabled |

## Select catalog view

The **[!UICONTROL Catalog view]** selector on the Merchandising Rules page does two things:

1. **Filters the table** – Shows only rules (and their details) that apply to the selected catalog view.
1. **Sets the scope for new rules** – When you [create a rule](add.md), the selected catalog view is used as the rule's scope. Options are *All views* or a specific [catalog view](https://experienceleague.adobe.com/en/docs/commerce/optimizer/setup/catalog-view).

   - **All views** – The rule applies to all catalog views. Search and ranking behavior is the same across every storefront that uses the catalog.
   - **Catalog view** – The rule applies only to the selected catalog view (for example, one storefront, region, dealer, or brand). Use this when different catalog views need different merchandising logic.

For details on creating a rule and setting its scope, see [Create and manage rules](add.md).

### Why create a rule per catalog view?

Create rules per catalog view when different storefronts, regions, or brands need different search and ranking behavior. Examples:

- **Dealer or distributor networks** – Each dealer has its own catalog view; you want different pinned, boosted, or buried products per dealer.
- **Multi-region** – Separate catalog views for EU, US, or other regions with region-specific merchandising rules.
- **Multi-brand** – Each brand has its own catalog view and you want brand-specific rules (for example, different default ranking or promoted products per brand).

Behavioral data that powers [intelligent ranking](add.md#intelligent-ranking) (such as most viewed, most purchased, trending) is calculated per catalog view by default. Rules that use intelligent ranking therefore reflect that catalog view's shopper behavior. When your account has a large number of catalog views, the system may aggregate behavioral data globally to maintain performance; in that case, ranking can be influenced more by high-traffic catalog views, and relevancy for lower-traffic views may be reduced. See [Limits and boundaries](https://experienceleague.adobe.com/en/docs/commerce/optimizer/boundaries-limits) for current limits.

### How to set up a rule per catalog view

1. On the *Merchandising Rules* workspace, use the **[!UICONTROL Catalog view]** dropdown to select the catalog view where the rule should apply.
1. Click **[!UICONTROL Create rule]**.

   The rule you create is scoped to the selected catalog view.
1. Build your rule in the [rule editor](add.md).

   In the editor, define the conditions, events, and details that apply to the rule type. Search suppression rules use query conditions to block results only in the selected catalog view. They do not change product visibility through category navigation, merchandising pages, recommendations, or direct product URLs.

You cannot change the catalog view (scope) of a rule after it is created. To apply similar logic to another catalog view, create a new rule and select that catalog view before creating.
