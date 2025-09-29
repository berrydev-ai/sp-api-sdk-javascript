# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferSchedule

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transferScheduleId** | **String** | The unique identifier provided by Amazon to the scheduled transfer  | 
**transactionType** | [**TransactionType**](TransactionType.md) | Type of the transfer  | 
**transactionSourceAccount** | [**TransactionAccount**](TransactionAccount.md) | Source bank account details in the scheduled transfer  | [optional] 
**transactionDestinationAccount** | [**TransactionAccount**](TransactionAccount.md) | Destination bank account details in the scheduled transfer. Here bankAccountCountryCode is a MANDATORY field  | 
**transferScheduleStatus** | [**TransferScheduleStatus**](TransferScheduleStatus.md) | Type of the transfer schedule. This information can be modified when updating a transfer schedule.  | 
**transferScheduleInformation** | [**TransferScheduleInformation**](TransferScheduleInformation.md) | Fields required for the scheduled transfer. This information can be modified when updating a transfer schedule.  | 
**paymentPreference** | [**PaymentPreference**](PaymentPreference.md) | Payment preference of the scheduled transfer. This information can be modified when updating a transfer schedule.  | [optional] 
**transferScheduleFailures** | [**[TransferScheduleFailures]**](TransferScheduleFailures.md) | Collection that holds Transfer Schedules that has been cancelled or failed due to certain reasons.  | 


