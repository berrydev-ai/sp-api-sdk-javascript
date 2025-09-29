# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.BankAccount

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accountId** | **String** | The unique identifier provided by Amazon to identify the account  | [optional] 
**accountHolderName** | **String** | BankAccount holder's name (expected to be Amazon customer)  | [optional] 
**bankAccountNumberFormat** | [**BankAccountNumberFormat**](BankAccountNumberFormat.md) | Format in which the Bank BankAccount is provided  | 
**bankName** | **String** | The name of the bank, for all Amazon Seller Wallet account the value will be Amazon Seller Wallet  | [optional] 
**bankAccountOwnershipType** | [**BankAccountOwnershipType**](BankAccountOwnershipType.md) | Type of the Bank BankAccount is provided, for all Amazon Seller Wallet account the value will be SELF  | 
**routingNumber** | **String** | Routing number for automated clearing house transfers, for all Amazon Seller Wallet account the value will be denoted by nine cosecutive 0's,   | 
**bankNumberFormat** | [**BankNumberFormat**](BankNumberFormat.md) | Bank account number format or routing number type.  | 
**accountCountryCode** | **String** | The two digit country code, in ISO 3166 format.  | 
**accountCurrency** | **String** | BankAccount currency code in ISO 4217 format  | 
**bankAccountNumberTail** | **String** | Last 3 digit of the bank account number, for all Amazon Seller Wallet account the value will be three consecutive 0's  | 
**bankAccountHolderStatus** | [**BankAccountHolderStatus**](BankAccountHolderStatus.md) | Bank account holder compliance status  | [optional] 


