# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferPreviewApi

All URIs are relative to *https://sellingpartnerapi-na.amazon.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getTransferPreview**](TransferPreviewApi.md#getTransferPreview) | **GET** /finances/transfers/wallet/2024-03-01/transferPreview | Fetch potential fees that could be applied on a transaction on the basis of the source and destination country currency code


<a name="getTransferPreview"></a>
# **getTransferPreview**
> TransferRatePreview getTransferPreview(sourceCountryCode, sourceCurrencyCode, destinationCountryCode, destinationCurrencyCode, baseAmount, marketplaceId)

Fetch potential fees that could be applied on a transaction on the basis of the source and destination country currency code

Returns list of potential fees on a transaction based on the source and destination country currency code

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferPreviewApi();

let sourceCountryCode = "US"; // String | Represents 2 character country code of source transaction account in ISO 3166 standard format.

let sourceCurrencyCode = "USD"; // String | Represents 3 letter currency code in ISO 4217 standard format of the source transaction country.

let destinationCountryCode = "FR"; // String | Represents 2 character country code of destination transaction account in ISO 3166 standard format.

let destinationCurrencyCode = "EUR"; // String | Represents 3 letter currency code in ISO 4217 standard format of the destination transaction country.

let baseAmount = 1000.0; // Number | Represents the base transaction amount without any markup fees, rates that will be used to get the transfer preview.

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.getTransferPreview(sourceCountryCode, sourceCurrencyCode, destinationCountryCode, destinationCurrencyCode, baseAmount, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sourceCountryCode** | **String**| Represents 2 character country code of source transaction account in ISO 3166 standard format. | 
 **sourceCurrencyCode** | **String**| Represents 3 letter currency code in ISO 4217 standard format of the source transaction country. | 
 **destinationCountryCode** | **String**| Represents 2 character country code of destination transaction account in ISO 3166 standard format. | 
 **destinationCurrencyCode** | **String**| Represents 3 letter currency code in ISO 4217 standard format of the destination transaction country. | 
 **baseAmount** | **Number**| Represents the base transaction amount without any markup fees, rates that will be used to get the transfer preview. | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**TransferRatePreview**](TransferRatePreview.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

