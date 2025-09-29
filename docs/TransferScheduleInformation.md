# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.TransferScheduleInformation

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduleStartDate** | **Date** | Field to specify start date of the scheduled transfer  | [optional] 
**scheduleEndDate** | **Date** | Field to specify end date of the scheduled transfer  | [optional] 
**scheduleExpression** | [**ScheduleExpression**](ScheduleExpression.md) | Field to specify expression for how often the schedule transfer repeats. Refer to this documentation: https://docs.aws.amazon.com/scheduler/latest/APIReference/API_CreateSchedule.html  | [optional] 
**scheduleType** | [**ScheduleTransferType**](ScheduleTransferType.md) | Field to specify type of the transfer being scheduled | [optional] 


