# AmazonShippingApi.CreateClaimRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**trackingId** | [**TrackingId**](TrackingId.md) |  | 
**declaredValue** | [**Currency**](Currency.md) | This is required for off-Amazon shipments to determine value of shipments | [optional] 
**claimReason** | [**ClaimReason**](ClaimReason.md) |  | 
**isReplacementPackageSent** | **Boolean** | Applicable for only On Amazon shipments to identify if replacement was sent | [optional] 
**proofs** | [**ClaimProofURLs**](ClaimProofURLs.md) |  | [optional] 
**settlementType** | [**SettlementType**](SettlementType.md) |  | 


