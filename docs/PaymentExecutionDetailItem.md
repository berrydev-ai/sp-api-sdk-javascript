# SellingPartnerApiForOrders.PaymentExecutionDetailItem

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment** | [**Money**](Money.md) |  | 
**paymentMethod** | **String** | The sub-payment method for an order.   **Possible values**: * `COD`: Cash on delivery  * `GC`: Gift card  * `PointsAccount`: Amazon Points  * `Invoice`: Invoice  * `CreditCard`: Credit card  * `Pix`: Pix  * `Other`: Other. | 
**acquirerId** | **String** | The Brazilian Taxpayer Identifier (CNPJ) of the payment processor or acquiring bank that authorizes the payment.   **Note**: This attribute is only available for orders in the Brazil (BR) marketplace when the `PaymentMethod` is `CreditCard` or `Pix`. | [optional] 
**cardBrand** | **String** | The card network or brand used in the payment transaction (for example, Visa or Mastercard).   **Note**: This attribute is only available for orders in the Brazil (BR) marketplace when the `PaymentMethod` is `CreditCard`. | [optional] 
**authorizationCode** | **String** | The unique code that confirms the payment authorization.   **Note**: This attribute is only available for orders in the Brazil (BR) marketplace when the `PaymentMethod` is `CreditCard` or `Pix`. | [optional] 


