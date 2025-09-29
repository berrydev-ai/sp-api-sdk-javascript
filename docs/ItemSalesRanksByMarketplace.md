# SellingPartnerApiForCatalogItems.ItemSalesRanksByMarketplace

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**marketplaceId** | **String** | Amazon marketplace identifier. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 
**classificationRanks** | [**[ItemClassificationSalesRank]**](ItemClassificationSalesRank.md) | Sales ranks of an Amazon catalog item for a `marketplaceId`, grouped by classification. | [optional] 
**displayGroupRanks** | [**[ItemDisplayGroupSalesRank]**](ItemDisplayGroupSalesRank.md) | Sales ranks of an Amazon catalog item for a `marketplaceId`, grouped by website display group. | [optional] 


