<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.en/blob/main/help/_includes/ccdm-shared/merchandising/facets/type.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Types of Facets

Facets come in a variety of types and they appear in the *Filters* list only when relevant. The list of available facets changes according to the products returned. The following characteristics affect their presentation and behavior:

- Pinned facets—The most commonly-used facets can be pinned to the top of the list. The remaining facets are listed in *Sort type* order after the pinned facets.
- Dynamic facets—Product attributes that [Adobe AI](https://business.adobe.com/ai.html) finds most relevant to a product set and query. The calculation takes into account the attribute metadata of the entire catalog and determines at query time the most relevant facets for the query.
- Price facets—Return products by price range. In the [*Settings*](https://experienceleague.adobe.com/en/docs/commerce/optimizer/settings) workspace, specify the number of selections and the interval value for each price range. The default values are 8 selections with an interval value of 5. It takes about 15 minutes for updated settings to appear on the storefront.

## Facet labels

You can edit facet labels from the [faceting workspace](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/facets/workspace).

## Sort type

All facets rendered for the storefront are sorted alphabetically or by count.

| Sort type | Description |
|--- |--- |
| Alphabetic | In the storefront *Filters* list, facets are sorted alphabetically. |
| Count | Facets can also be sorted by the number of values found per facet in the current set of returned products. |
