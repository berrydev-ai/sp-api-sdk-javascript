# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sourceAccountId** | **String** | The unique identifier of the source Amazon SW bank account from where the money needs to be debited  | 
**sourceCurrencyCode** | **String** | Represents 3 letter currency code in ISO 4217 standard format of the source payment method country  | 
**destinationAccountId** | **String** | Optional field to specify the unique identifier of the destination bank account where the money needs to be deposited  | 
**destinationTransactionInstrument** | [**TransactionInstrumentDetails**](TransactionInstrumentDetails.md) | Destination bank account details of the transaction request  | 
**transactionType** | [**TransactionType**](TransactionType.md) | Type of the scheduled transaction  | 
**transferScheduleInformation** | [**TransferScheduleInformation**](TransferScheduleInformation.md) | Fields required for the scheduled transfer  | 
**paymentPreference** | [**PaymentPreference**](PaymentPreference.md) | Payment preference of the scheduled transfer  | 
**transferScheduleStatus** | [**TransferScheduleStatus**](TransferScheduleStatus.md) | Type of the transaction schedule which is mandatory field in request body if a transfer schedule needs to be updated  | [optional] 


