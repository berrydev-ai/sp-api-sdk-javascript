# TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi

All URIs are relative to *https://sellingpartnerapi-na.amazon.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getBrowseNodeReturnTopics**](CustomerFeedbackApi.md#getBrowseNodeReturnTopics) | **GET** /customerFeedback/2024-06-01/browseNodes/{browseNodeId}/returns/topics | 
[**getBrowseNodeReturnTrends**](CustomerFeedbackApi.md#getBrowseNodeReturnTrends) | **GET** /customerFeedback/2024-06-01/browseNodes/{browseNodeId}/returns/trends | 
[**getBrowseNodeReviewTopics**](CustomerFeedbackApi.md#getBrowseNodeReviewTopics) | **GET** /customerFeedback/2024-06-01/browseNodes/{browseNodeId}/reviews/topics | 
[**getBrowseNodeReviewTrends**](CustomerFeedbackApi.md#getBrowseNodeReviewTrends) | **GET** /customerFeedback/2024-06-01/browseNodes/{browseNodeId}/reviews/trends | 
[**getItemBrowseNode**](CustomerFeedbackApi.md#getItemBrowseNode) | **GET** /customerFeedback/2024-06-01/items/{asin}/browseNode | 
[**getItemReviewTopics**](CustomerFeedbackApi.md#getItemReviewTopics) | **GET** /customerFeedback/2024-06-01/items/{asin}/reviews/topics | 
[**getItemReviewTrends**](CustomerFeedbackApi.md#getItemReviewTrends) | **GET** /customerFeedback/2024-06-01/items/{asin}/reviews/trends | 


<a name="getBrowseNodeReturnTopics"></a>
# **getBrowseNodeReturnTopics**
> BrowseNodeReturnTopicsResponse getBrowseNodeReturnTopics(browseNodeId, marketplaceId)



Retrieve the topics that customers mention when they return items in a browse node.

### Example
```javascript
import {TheSellingPartnerApiForCustomerFeedback} from 'the_selling_partner_api_for_customer_feedback';

let apiInstance = new TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi();

let browseNodeId = "browseNodeId_example"; // String | A browse node ID is a unique identifier for a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content.

let marketplaceId = "marketplaceId_example"; // String | The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids.

apiInstance.getBrowseNodeReturnTopics(browseNodeId, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **browseNodeId** | **String**| A browse node ID is a unique identifier for a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content. | 
 **marketplaceId** | **String**| The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids. | 

### Return type

[**BrowseNodeReturnTopicsResponse**](BrowseNodeReturnTopicsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getBrowseNodeReturnTrends"></a>
# **getBrowseNodeReturnTrends**
> BrowseNodeReturnTrendsResponse getBrowseNodeReturnTrends(browseNodeId, marketplaceId)



Retrieve the trends of topics that customers mention when they return items in a browse node.

### Example
```javascript
import {TheSellingPartnerApiForCustomerFeedback} from 'the_selling_partner_api_for_customer_feedback';

let apiInstance = new TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi();

let browseNodeId = "browseNodeId_example"; // String | A browse node ID is a unique identifier of a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content.

let marketplaceId = "marketplaceId_example"; // String | The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids.

apiInstance.getBrowseNodeReturnTrends(browseNodeId, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **browseNodeId** | **String**| A browse node ID is a unique identifier of a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content. | 
 **marketplaceId** | **String**| The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids. | 

### Return type

[**BrowseNodeReturnTrendsResponse**](BrowseNodeReturnTrendsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getBrowseNodeReviewTopics"></a>
# **getBrowseNodeReviewTopics**
> BrowseNodeReviewTopicsResponse getBrowseNodeReviewTopics(browseNodeId, marketplaceId, sortBy)



Retrieve a browse node's ten most positive and ten most negative review topics.

### Example
```javascript
import {TheSellingPartnerApiForCustomerFeedback} from 'the_selling_partner_api_for_customer_feedback';

let apiInstance = new TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi();

let browseNodeId = "browseNodeId_example"; // String | The ID of a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content.

let marketplaceId = "marketplaceId_example"; // String | The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids.

let sortBy = "MENTIONS"; // String | The metric by which to sort the data in the response.

apiInstance.getBrowseNodeReviewTopics(browseNodeId, marketplaceId, sortBy).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **browseNodeId** | **String**| The ID of a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content. | 
 **marketplaceId** | **String**| The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids. | 
 **sortBy** | **String**| The metric by which to sort the data in the response. | 

### Return type

[**BrowseNodeReviewTopicsResponse**](BrowseNodeReviewTopicsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getBrowseNodeReviewTrends"></a>
# **getBrowseNodeReviewTrends**
> BrowseNodeReviewTrendsResponse getBrowseNodeReviewTrends(browseNodeId, marketplaceId)



Retrieve the positive and negative review trends of items in a browse node for the past six months.

### Example
```javascript
import {TheSellingPartnerApiForCustomerFeedback} from 'the_selling_partner_api_for_customer_feedback';

let apiInstance = new TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi();

let browseNodeId = "browseNodeId_example"; // String | A browse node ID is a unique identifier of a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content.

let marketplaceId = "marketplaceId_example"; // String | The marketplace ID is the globally unique identifier of a marketplace. For more information, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.getBrowseNodeReviewTrends(browseNodeId, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **browseNodeId** | **String**| A browse node ID is a unique identifier of a browse node. A browse node is a named location in a browse tree that is used for navigation, product classification, and website content. | 
 **marketplaceId** | **String**| The marketplace ID is the globally unique identifier of a marketplace. For more information, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**BrowseNodeReviewTrendsResponse**](BrowseNodeReviewTrendsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getItemBrowseNode"></a>
# **getItemBrowseNode**
> BrowseNodeResponse getItemBrowseNode(asin, marketplaceId)



This API returns the associated browse node of the requested ASIN. A browse node is a location in a browse tree that is used for navigation, product classification, and website content on the Amazon retail website.

### Example
```javascript
import {TheSellingPartnerApiForCustomerFeedback} from 'the_selling_partner_api_for_customer_feedback';

let apiInstance = new TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi();

let asin = "asin_example"; // String | The Amazon Standard Identification Number (ASIN) is the unique identifier of a product within a marketplace.

let marketplaceId = "marketplaceId_example"; // String | The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids.

apiInstance.getItemBrowseNode(asin, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **asin** | **String**| The Amazon Standard Identification Number (ASIN) is the unique identifier of a product within a marketplace. | 
 **marketplaceId** | **String**| The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids. | 

### Return type

[**BrowseNodeResponse**](BrowseNodeResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getItemReviewTopics"></a>
# **getItemReviewTopics**
> ItemReviewTopicsResponse getItemReviewTopics(asin, marketplaceId, sortBy)



Retrieve an item's ten most positive and ten most negative review topics.

### Example
```javascript
import {TheSellingPartnerApiForCustomerFeedback} from 'the_selling_partner_api_for_customer_feedback';

let apiInstance = new TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi();

let asin = "asin_example"; // String | The Amazon Standard Identification Number (ASIN) is the unique identifier of a product within a marketplace. The value must be a child ASIN.

let marketplaceId = "marketplaceId_example"; // String | The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids.

let sortBy = "MENTIONS"; // String | The metric by which to sort data in the response.

apiInstance.getItemReviewTopics(asin, marketplaceId, sortBy).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **asin** | **String**| The Amazon Standard Identification Number (ASIN) is the unique identifier of a product within a marketplace. The value must be a child ASIN. | 
 **marketplaceId** | **String**| The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids. | 
 **sortBy** | **String**| The metric by which to sort data in the response. | 

### Return type

[**ItemReviewTopicsResponse**](ItemReviewTopicsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getItemReviewTrends"></a>
# **getItemReviewTrends**
> ItemReviewTrendsResponse getItemReviewTrends(asin, marketplaceId)



Retrieve an item's positive and negative review trends for the past six months.

### Example
```javascript
import {TheSellingPartnerApiForCustomerFeedback} from 'the_selling_partner_api_for_customer_feedback';

let apiInstance = new TheSellingPartnerApiForCustomerFeedback.CustomerFeedbackApi();

let asin = "asin_example"; // String | The Amazon Standard Identification Number (ASIN) is the unique identifier of a product within a marketplace. This API takes child ASIN as an input.

let marketplaceId = "marketplaceId_example"; // String | The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids.

apiInstance.getItemReviewTrends(asin, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **asin** | **String**| The Amazon Standard Identification Number (ASIN) is the unique identifier of a product within a marketplace. This API takes child ASIN as an input. | 
 **marketplaceId** | **String**| The MarketplaceId is the globally unique identifier of a marketplace, you can refer to the marketplaceId here : https://developer-docs.amazon.com/sp-api/docs/marketplace-ids. | 

### Return type

[**ItemReviewTrendsResponse**](ItemReviewTrendsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

