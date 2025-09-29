# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.AccountsApi

All URIs are relative to *https://sellingpartnerapi-na.amazon.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getAccount**](AccountsApi.md#getAccount) | **GET** /finances/transfers/wallet/2024-03-01/accounts/{accountId} | Find particular Amazon SW account by Amazon account identifier
[**listAccountBalances**](AccountsApi.md#listAccountBalances) | **GET** /finances/transfers/wallet/2024-03-01/accounts/{accountId}/balance | Find balance in particular Amazon SW account by Amazon account identifier
[**listAccounts**](AccountsApi.md#listAccounts) | **GET** /finances/transfers/wallet/2024-03-01/accounts | Get all Amazon SW accounts for the seller


<a name="getAccount"></a>
# **getAccount**
> BankAccount getAccount(accountId, marketplaceId)

Find particular Amazon SW account by Amazon account identifier

Retrieve a Seller Wallet bank account by Amazon account identifier.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.AccountsApi();

let accountId = "amzn1.account.AGUGL2EM3ZHYSRJWH2UCRPIM5JFQ"; // String | ID of the Amazon SW account

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.getAccount(accountId, marketplaceId).then((data) => {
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

### Return type

[**BankAccount**](BankAccount.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="listAccountBalances"></a>
# **listAccountBalances**
> BalanceListing listAccountBalances(accountId, marketplaceId)

Find balance in particular Amazon SW account by Amazon account identifier

Retrieve the balance in a given Seller Wallet bank account.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.AccountsApi();

let accountId = "amzn1.account.AGUGL2EM3ZHYSRJWH2UCRPIM5JFQ"; // String | ID of the Amazon SW account

let marketplaceId = "A1RKKUPIHCS9HS"; // String | The marketplace for which items are returned. The marketplace ID is the globally unique identifier of a marketplace. To find the ID for your marketplace, refer to [Marketplace IDs](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids).

apiInstance.listAccountBalances(accountId, marketplaceId).then((data) => {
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

### Return type

[**BalanceListing**](BalanceListing.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="listAccounts"></a>
# **listAccounts**
> BankAccountListing listAccounts(marketplaceId)

Get all Amazon SW accounts for the seller

Get Seller Wallet accounts for a seller.

### Example
```javascript
import {TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide} from 'the_selling_partner_api_for_amazon_seller_wallet_open_banking_api_specfor_more_information_refer_to_the__seller_wallet_open_banking_api_use_case_guide_docseller_wallet_open_banking_api_v2024_03_01_use_case_guide';

let apiInstance = new TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.AccountsApi();

let marketplaceId = "A1RKKUPIHCS9HS"; // String | A marketplace identifier. Specifies the marketplace for which items are returned.

apiInstance.listAccounts(marketplaceId).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplaceId** | **String**| A marketplace identifier. Specifies the marketplace for which items are returned. | 

### Return type

[**BankAccountListing**](BankAccountListing.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

