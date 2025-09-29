# TheSellingPartnerApiForAutomotive.Vehicle

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**make** | **String** | Vehicle Brand. | 
**model** | **String** | Specific model of a vehicle. | 
**variantName** | **String** | Name of the vehicle variant. | [optional] 
**bodyStyle** | **String** | Body style of vehicle (example: Hatchback, Cabriolet). | [optional] 
**driveType** | **String** | Drive type of vehicle(example: Rear wheel drive). | [optional] 
**energy** | **String** | Energy Source for the vehicle(example: Petrol) | [optional] 
**engineOutput** | [**[EngineOutput]**](EngineOutput.md) | Engine output of vehicle. | [optional] 
**manufacturingStartDate** | [**MonthAndYear**](MonthAndYear.md) | Vehicle manufacturing start date. | [optional] 
**manufacturingStopDate** | [**MonthAndYear**](MonthAndYear.md) | Vehicle manufacturing stop date. If it is empty, then the vehicle is still being manufactured. | [optional] 
**lastProcessedDate** | **String** | The date on which the vehicle was last updated, in ISO-8601 date/time format. | [optional] 
**status** | [**VehicleStatusInCatalog**](VehicleStatusInCatalog.md) | Denotes if the vehicle is active or deleted from Amazon's catalog. | [optional] 
**identifiers** | [**[VehicleIdentifiers]**](VehicleIdentifiers.md) | Identifiers that can be used to identify the vehicle uniquely | 


