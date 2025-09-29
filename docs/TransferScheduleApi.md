# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleApi

All URIs are relative to *https://sellingpartnerapi-na.amazon.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createTransferSchedule**](TransferScheduleApi.md#createTransferSchedule) | **POST** /finances/transfers/wallet/2024-03-01/transferSchedules | Create a transfer schedule request from Amazon SW account to another customer provided account
[**deleteScheduleTransaction**](TransferScheduleApi.md#deleteScheduleTransaction) | **DELETE** /finances/transfers/wallet/2024-03-01/transferSchedules/{transferScheduleId} | Delete a transaction request that is scheduled from Amazon Seller Wallet account to another customer-provided account
[**getTransferSchedule**](TransferScheduleApi.md#getTransferSchedule) | **GET** /finances/transfers/wallet/2024-03-01/transferSchedules/{transferScheduleId} | Find particular Amazon Seller Wallet account transfer schedule by Amazon transfer schedule identifier
[**listTransferSchedules**](TransferScheduleApi.md#listTransferSchedules) | **GET** /finances/transfers/wallet/2024-03-01/transferSchedules | The API will return all the transfer schedules for a given Amazon SW account
[**updateTransferSchedule**](TransferScheduleApi.md#updateTransferSchedule) | **PUT** /finances/transfers/wallet/2024-03-01/transferSchedules | Update a transfer schedule information. Only fields (i.e; transferScheduleInformation, paymentPreference, transferScheduleStatus) in the request body can be updated.


<a name="createTransferSchedule"></a>
# **createTransferSchedule**
> TransferSchedule createTransferSchedule(body, destAccountDigitalSignature, amountDigitalSignature, marketplaceId)

Create a transfer schedule request from Amazon SW account to another customer provided account

Create a transfer schedule request from a Seller Wallet account to another customer-provided account.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleApi();

let body = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleRequest(); // TransferScheduleRequest | Defines the actual payload of the request

let destAccountDigitalSignature = "U8AsRXdh5fvjozFIv6vRUal1EHdFHhrCArIgmWbPtW0HuTlN_LPteg8G8tbvF4QmoRekOO84nQxg8j4gs0wEyAktg2Sm80a_FaTswv-U8XUXGHZ1UBagGD9zEPrGBbia_N5gm4fCOW-V3mSieblwBiUyq8frUYL606WtuStHtE3zJgaj9-B1ObhudxxQALuBKjPeksc7-qyrT8lwchdkiaprNwsqpv3aKid7Ux3uwEzxiEedO3QWvv6nCZnNNxK-zz2Zj6tPDE_mgQk5tJv4xRgMxtcTMmr7_ce4A9wqRxQqwBerIHpOIzpZizmXAG56uG8-hJojmPwnsPif7ihMuw"; // String | Digital signature for the destination bank account details.

let amountDigitalSignature = "1EHdFHhrCArIgmWbPtW0HuTlN_LPteg8G8tbvF4QmoRekOO84nQxg8j4gs0wEyAktg2Sm80a_FaTswv-U8XUXGHZ1UBagGD9zEPrGBbia_N5gm4fCOW-qyrT8lwchdkiaprNwsqpv3aKid7Ux3uwEzxiEedO3QWvv6nCZnNNxK-zz2Zj6tPDE_mgQk5tJv4xRgMxtcTMmr7"; // String | Digital signature for the source currency transaction amount.

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.createTransferSchedule(body, destAccountDigitalSignature, amountDigitalSignature, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**TransferScheduleRequest**](TransferScheduleRequest.md)| Defines the actual payload of the request | 
 **destAccountDigitalSignature** | **String**| Digital signature for the destination bank account details. | 
 **amountDigitalSignature** | **String**| Digital signature for the source currency transaction amount. | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**TransferSchedule**](TransferSchedule.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteScheduleTransaction"></a>
# **deleteScheduleTransaction**
> DeleteTransferSchedule deleteScheduleTransaction(transferScheduleId, marketplaceId)

Delete a transaction request that is scheduled from Amazon Seller Wallet account to another customer-provided account

Delete a transaction request that is scheduled from Amazon Seller Wallet account to another customer-provided account.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleApi();

let transferScheduleId = "amzn1.scheduletransfer.AGUGL2EM3ZHYSRJWH2UCRPIM5JFQ"; // String | A unique reference ID for a scheduled transfer.

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.deleteScheduleTransaction(transferScheduleId, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transferScheduleId** | **String**| A unique reference ID for a scheduled transfer. | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**DeleteTransferSchedule**](DeleteTransferSchedule.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getTransferSchedule"></a>
# **getTransferSchedule**
> TransferSchedule getTransferSchedule(transferScheduleId, marketplaceId)

Find particular Amazon Seller Wallet account transfer schedule by Amazon transfer schedule identifier

Find a particular Amazon Seller Wallet account transfer schedule.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleApi();

let transferScheduleId = "amzn1.transferschedule.AKNWCDNVP3FNJDCLK876"; // String | The schedule ID of the Amazon Seller Wallet transfer.

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.getTransferSchedule(transferScheduleId, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transferScheduleId** | **String**| The schedule ID of the Amazon Seller Wallet transfer. | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**TransferSchedule**](TransferSchedule.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="listTransferSchedules"></a>
# **listTransferSchedules**
> TransferScheduleListing listTransferSchedules(accountId, marketplaceId, opts)

The API will return all the transfer schedules for a given Amazon SW account

Retrieve transfer schedules of a Seller Wallet bank account.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleApi();

let accountId = "amzn1.account.AGUGL2EM3ZHYSRJWH2UCRPIM5JFQ"; // String | ID of the Amazon SW account

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

let opts = { 
  'nextPageToken': "Next Page Token" // String | Pagination token to retrieve a specific page of results.
};
apiInstance.listTransferSchedules(accountId, marketplaceId, opts).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **String**| ID of the Amazon SW account | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 
 **nextPageToken** | **String**| Pagination token to retrieve a specific page of results. | [optional] 

### Return type

[**TransferScheduleListing**](TransferScheduleListing.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateTransferSchedule"></a>
# **updateTransferSchedule**
> TransferSchedule updateTransferSchedule(body, destAccountDigitalSignature, amountDigitalSignature, marketplaceId)

Update a transfer schedule information. Only fields (i.e; transferScheduleInformation, paymentPreference, transferScheduleStatus) in the request body can be updated.

Returns a transfer belonging to the updated scheduled transfer request

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleApi();

let body = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferSchedule(); // TransferSchedule | Defines the actual payload of the scheduled transfer request that is to be updated. 

let destAccountDigitalSignature = "U8AsRXdh5fvjozFIv6vRUal1EHdFHhrCArIgmWbPtW0HuTlN_LPteg8G8tbvF4QmoRekOO84nQxg8j4gs0wEyAktg2Sm80a_FaTswv-U8XUXGHZ1UBagGD9zEPrGBbia_N5gm4fCOW-V3mSieblwBiUyq8frUYL606WtuStHtE3zJgaj9-B1ObhudxxQALuBKjPeksc7-qyrT8lwchdkiaprNwsqpv3aKid7Ux3uwEzxiEedO3QWvv6nCZnNNxK-zz2Zj6tPDE_mgQk5tJv4xRgMxtcTMmr7_ce4A9wqRxQqwBerIHpOIzpZizmXAG56uG8-hJojmPwnsPif7ihMuw"; // String | Digital signature for the destination bank account details.

let amountDigitalSignature = "1EHdFHhrCArIgmWbPtW0HuTlN_LPteg8G8tbvF4QmoRekOO84nQxg8j4gs0wEyAktg2Sm80a_FaTswv-U8XUXGHZ1UBagGD9zEPrGBbia_N5gm4fCOW-qyrT8lwchdkiaprNwsqpv3aKid7Ux3uwEzxiEedO3QWvv6nCZnNNxK-zz2Zj6tPDE_mgQk5tJv4xRgMxtcTMmr7"; // String | Digital signature for the source currency transaction amount.

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.updateTransferSchedule(body, destAccountDigitalSignature, amountDigitalSignature, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**TransferSchedule**](TransferSchedule.md)| Defines the actual payload of the scheduled transfer request that is to be updated.  | 
 **destAccountDigitalSignature** | **String**| Digital signature for the destination bank account details. | 
 **amountDigitalSignature** | **String**| Digital signature for the source currency transaction amount. | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**TransferSchedule**](TransferSchedule.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

