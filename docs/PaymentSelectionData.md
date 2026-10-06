# PaymentSelectionData

Schema for payment selection data provided by frontend/user.  Used to select the payment method and partner when finalizing an order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**partner** | [**PaymentPartner**](PaymentPartner.md) | Payment partner | 
**payment_method_id** | **str** | ID of the PaymentMethod from TiruPay. Can be optional for Partner Hosted Checkout. Warning: features will only be activated AFTER the payment was completed, if the payment method is not set during finalization. | [optional] 
**checkout_mode** | [**CheckoutMode**](CheckoutMode.md) | Checkout mode | [optional] 
**capture_mode** | [**CaptureMode**](CaptureMode.md) | Capture mode | [optional] 
**partner_mandate_id** | **str** | Partner mandate ID for recurring payments (use this if mandate already exists) | [optional] 
**mollie_card_token** | **str** | Mollie card token for credit card payments | [optional] 
**final_redirect_url** | **str** | URL to redirect customer after payment completion | [optional] 
**sepa_mandate_reference** | **str** | SEPA mandate reference for new mandate creation | [optional] 
**sepa_signature_date** | **str** | SEPA signature date for new mandate creation | [optional] 
**sepa_customer_bic** | **str** | Customer BIC for SEPA mandate creation | [optional] 
**sepa_customer_iban** | **str** | Customer IBAN for SEPA mandate creation | [optional] 
**sepa_mandate_file_id** | **str** | Mandate file ID for SEPA mandate creation (Nemo only) | [optional] 
**sepa_customer_name_override** | **str** | SEPA Customer Name override | [optional] 
**paypal_billing_agreement_id** | **str** | PayPal billing agreement ID for new mandate creation | [optional] 
**paypal_vault_id** | **str** | PayPal vault ID for new mandate creation | [optional] 
**expected_gross_amount** | [**ExpectedGrossAmount**](ExpectedGrossAmount.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payment_selection_data import PaymentSelectionData

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentSelectionData from a JSON string
payment_selection_data_instance = PaymentSelectionData.from_json(json)
# print the JSON string representation of the object
print(PaymentSelectionData.to_json())

# convert the object into a dict
payment_selection_data_dict = payment_selection_data_instance.to_dict()
# create an instance of PaymentSelectionData from a dict
payment_selection_data_from_dict = PaymentSelectionData.from_dict(payment_selection_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


