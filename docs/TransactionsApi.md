# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransactionsApi

All URIs are relative to *https://sellingpartnerapi-na.amazon.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createTransaction**](TransactionsApi.md#createTransaction) | **POST** /finances/transfers/wallet/2024-03-01/transactions | Create a transaction request from Amazon SW account to another customer provided account
[**getTransaction**](TransactionsApi.md#getTransaction) | **GET** /finances/transfers/wallet/2024-03-01/transactions/{transactionId} | Find particular Amazon SW account transaction by Amazon transaction identifier
[**listAccountTransactions**](TransactionsApi.md#listAccountTransactions) | **GET** /finances/transfers/wallet/2024-03-01/transactions | The API will return all the transactions for a given Amazon SW account sorted by the transaction request date


<a name="createTransaction"></a>
# **createTransaction**
> CreateTransactionResponse createTransaction(body, destAccountDigitalSignature, amountDigitalSignature, marketplaceId)

Create a transaction request from Amazon SW account to another customer provided account

Create a transaction request from a Seller Wallet account to another customer-provided account.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransactionsApi();

let body = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransactionInitiationRequest(); // TransactionInitiationRequest | Defines the actual payload of the request

let destAccountDigitalSignature = "U8AsRXdh5fvjozFIv6vRUal1EHdFHhrCArIgmWbPtW0HuTlN_LPteg8G8tbvF4QmoRekOO84nQxg8j4gs0wEyAktg2Sm80a_FaTswv-U8XUXGHZ1UBagGD9zEPrGBbia_N5gm4fCOW-V3mSieblwBiUyq8frUYL606WtuStHtE3zJgaj9-B1ObhudxxQALuBKjPeksc7-qyrT8lwchdkiaprNwsqpv3aKid7Ux3uwEzxiEedO3QWvv6nCZnNNxK-zz2Zj6tPDE_mgQk5tJv4xRgMxtcTMmr7_ce4A9wqRxQqwBerIHpOIzpZizmXAG56uG8-hJojmPwnsPif7ihMuw"; // String | Digital signature for the destination bank account details.

let amountDigitalSignature = "1EHdFHhrCArIgmWbPtW0HuTlN_LPteg8G8tbvF4QmoRekOO84nQxg8j4gs0wEyAktg2Sm80a_FaTswv-U8XUXGHZ1UBagGD9zEPrGBbia_N5gm4fCOW-qyrT8lwchdkiaprNwsqpv3aKid7Ux3uwEzxiEedO3QWvv6nCZnNNxK-zz2Zj6tPDE_mgQk5tJv4xRgMxtcTMmr7"; // String | Digital signature for the source currency transaction amount.

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.createTransaction(body, destAccountDigitalSignature, amountDigitalSignature, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**TransactionInitiationRequest**](TransactionInitiationRequest.md)| Defines the actual payload of the request | 
 **destAccountDigitalSignature** | **String**| Digital signature for the destination bank account details. | 
 **amountDigitalSignature** | **String**| Digital signature for the source currency transaction amount. | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**CreateTransactionResponse**](CreateTransactionResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getTransaction"></a>
# **getTransaction**
> Transaction getTransaction(transactionId, marketplaceId)

Find particular Amazon SW account transaction by Amazon transaction identifier

Returns a transaction

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransactionsApi();

let transactionId = "amzn1.transaction.AGUGL2EM3ZHYSRJWH2UCRPIM5JFQ"; // String | ID of the Amazon SW transaction

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.getTransaction(transactionId, marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transactionId** | **String**| ID of the Amazon SW transaction | 
 **marketplaceId** | **String**| The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids). | 

### Return type

[**Transaction**](Transaction.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="listAccountTransactions"></a>
# **listAccountTransactions**
> TransactionListing listAccountTransactions(accountId, marketplaceId, opts)

The API will return all the transactions for a given Amazon SW account sorted by the transaction request date

Retrieve a list of transactions for a given Seller Wallet bank account.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransactionsApi();

let accountId = "amzn1.account.AGUGL2EM3ZHYSRJWH2UCRPIM5JFQ"; // String | ID of the Amazon SW account

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

let opts = { 
  'nextPageToken': "Next Page Token" // String | Pagination token to retrieve a specific page of results.
};
apiInstance.listAccountTransactions(accountId, marketplaceId, opts).then((data) => {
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

[**TransactionListing**](TransactionListing.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

