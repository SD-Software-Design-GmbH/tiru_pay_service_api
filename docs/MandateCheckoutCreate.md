# MandateCheckoutCreate

Schema for creating a mandate without an order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_id** | **str** |  | 
**service_id** | **str** |  | 
**partner** | [**PaymentPartner**](PaymentPartner.md) |  | 
**payment_method_id** | **str** |  | 
**sepa_mandate_reference** | **str** |  | [optional] 
**sepa_signature_date** | **str** |  | [optional] 
**sepa_customer_bic** | **str** |  | [optional] 
**sepa_customer_iban** | **str** |  | [optional] 
**sepa_mandate_file_id** | **str** |  | [optional] 
**sepa_customer_name_override** | **str** |  | [optional] 
**paypal_billing_agreement_id** | **str** |  | [optional] 
**paypal_vault_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.mandate_checkout_create import MandateCheckoutCreate

# TODO update the JSON string below
json = "{}"
# create an instance of MandateCheckoutCreate from a JSON string
mandate_checkout_create_instance = MandateCheckoutCreate.from_json(json)
# print the JSON string representation of the object
print(MandateCheckoutCreate.to_json())

# convert the object into a dict
mandate_checkout_create_dict = mandate_checkout_create_instance.to_dict()
# create an instance of MandateCheckoutCreate from a dict
mandate_checkout_create_from_dict = MandateCheckoutCreate.from_dict(mandate_checkout_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


