# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransactionAccount

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accountId** | **String** | The unique identifier provided by Amazon to identify the account  | [optional] 
**bankAccountHolderName** | **String** | BankAccount holder's name  | [optional] 
**bankName** | **String** | The name of the bank  | 
**bankAccountNumberFormat** | [**BankAccountNumberFormat**](BankAccountNumberFormat.md) | Bank account format  | 
**bankAccountNumberTail** | **String** | Last 3 digit of the bank account number  | [optional] 
**bankAccountCountryCode** | **String** | The two digit country code, in ISO 3166 format. This field is OPTIONAL for transactionSourceAccount object but is MANDATORY field for transactionDestinationAccount  | [optional] 
**bankAccountCurrency** | **String** | The currency code in ISO 4217 format  | 


