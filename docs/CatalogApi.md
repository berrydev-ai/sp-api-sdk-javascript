# SellingPartnerApiForCatalogItems.CatalogApi

All URIs are relative to *https://sellingpartnerapi-na.amazon.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**listCatalogCategories**](CatalogApi.md#listCatalogCategories) | **GET** /catalog/v0/categories | 


<a name="listCatalogCategories"></a>
# **listCatalogCategories**
> ListCatalogCategoriesResponse listCatalogCategories(marketplaceId, opts)



Returns the parent categories to which an item belongs, based on the specified ASIN or SellerSKU.  **Usage Plan:**  | Rate (requests per second) | Burst | | ---- | ---- | | 1 | 2 |  The `x-amzn-RateLimit-Limit` response header returns the usage plan rate limits that were applied to the requested operation, when available. The table above indicates the default rate and burst values for this operation. Selling partners whose business demands require higher throughput may see higher rate and burst values than those shown here. For more information, see [Usage Plans and Rate Limits in the Selling Partner API](doc:usage-plans-and-rate-limits-in-the-sp-api).

### Example
```javascript
import {SellingPartnerApiForCatalogItems} from 'selling_partner_api_for_catalog_items';

let apiInstance = new SellingPartnerApiForCatalogItems.CatalogApi();

let marketplaceId = "marketplaceId_example"; // String | A marketplace identifier. Specifies the marketplace for the item.

let opts = { 
  'ASIN': "ASIN_example", // String | The Amazon Standard Identification Number (ASIN) of the item.
  'sellerSKU': "sellerSKU_example" // String | Used to identify items in the given marketplace. SellerSKU is qualified by the seller's SellerId, which is included with every operation that you submit.
};
apiInstance.listCatalogCategories(marketplaceId, opts).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplaceId** | **String**| A marketplace identifier. Specifies the marketplace for the item. | 
 **ASIN** | **String**| The Amazon Standard Identification Number (ASIN) of the item. | [optional] 
 **sellerSKU** | **String**| Used to identify items in the given marketplace. SellerSKU is qualified by the seller's SellerId, which is included with every operation that you submit. | [optional] 

### Return type

[**ListCatalogCategoriesResponse**](ListCatalogCategoriesResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

