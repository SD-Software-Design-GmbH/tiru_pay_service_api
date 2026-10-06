# PaymentMethodPublicLite

Schema for returning a lightweight representation of a PaymentMethod.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**identifier** | **str** |  | 
**partner** | [**PaymentPartner**](PaymentPartner.md) |  | 
**is_active** | **bool** |  | 
**allows_manual_capture** | **bool** |  | 
**allows_mandate_creation** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.payment_method_public_lite import PaymentMethodPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentMethodPublicLite from a JSON string
payment_method_public_lite_instance = PaymentMethodPublicLite.from_json(json)
# print the JSON string representation of the object
print(PaymentMethodPublicLite.to_json())

# convert the object into a dict
payment_method_public_lite_dict = payment_method_public_lite_instance.to_dict()
# create an instance of PaymentMethodPublicLite from a dict
payment_method_public_lite_from_dict = PaymentMethodPublicLite.from_dict(payment_method_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


