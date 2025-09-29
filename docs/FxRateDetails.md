# TheSellingPartnerApiForAmazonSellerWalletOpenBankingApiSpecforMoreInformationReferToTheSellerWalletOpenBankingApiUseCaseGuideDocsellerWalletOpenBankingApiV20240301UseCaseGuide.FxRateDetails

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fxRateId** | **String** | Unique identifier assigned to the fees/foreign exchange Rate of a transaction.  | 
**baseRate** | [**BigDecimal**](BigDecimal.md) | This is the rate that will be market foreign exchange rate. For example: 1USD -> 86.0 INR.  | 
**effectiveFxRate** | [**BigDecimal**](BigDecimal.md) | Displays the foreign exchange rate which will be all rates and fees baked in (i.e; markup fees), example: market fx rate and international transaction fee.  | 
**rateDirection** | [**RateDirection**](RateDirection.md) | Rate Direction can refer to the way final amount is calculated.  | 


