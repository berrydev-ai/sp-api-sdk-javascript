# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransactionInitiationRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sourceAccountId** | **String** | The unique identifier of the source Amazon SW bank account from where the money needs to be debited  | 
**destinationAccountId** | **String** | Optional field to specify the unique identifier of the destination bank account where the money needs to be deposited  | [optional] 
**destinationTransactionInstrument** | [**TransactionInstrumentDetails**](TransactionInstrumentDetails.md) | Destination bank account details of the transaction request  | 
**transactionDescription** | **String** | A description of the transaction. | [optional] 
**customerPaymentReference** | **String** | If the payment is for VAT (Value-Added-Tax) then enter VAT identification number in this field which will be mandatory. The length constraint is 140 characters and do not allow user to enter any sensitive information other than VAT-ID. | [optional] 
**destinationAccountHolderAddress** | [**AccountHolderAddress**](AccountHolderAddress.md) | Destination bank account details of the transaction request  | [optional] 
**sourceAmount** | [**Currency**](Currency.md) | The transaction amount in the source account's currency format. Requests that use a currency other than the source bank account currency fail. | 
**transferRateDetails** | [**TransferRatePreview**](TransferRatePreview.md) | The fees and foreign exchange rates that apply to the transaction. Transfer Rate Preview is currently optional. This field is required when the third party honors the fees and rates of the Seller Wallet transaction. | [optional] 
**requestTime** | **Date** | The transaction initiation request time in date-time format  | 


