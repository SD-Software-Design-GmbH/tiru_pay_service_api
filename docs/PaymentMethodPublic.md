# PaymentMethodPublic

Schema for returning a PaymentMethod.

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
**revoke_deadline_days** | **int** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payment_method_public import PaymentMethodPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentMethodPublic from a JSON string
payment_method_public_instance = PaymentMethodPublic.from_json(json)
# print the JSON string representation of the object
print(PaymentMethodPublic.to_json())

# convert the object into a dict
payment_method_public_dict = payment_method_public_instance.to_dict()
# create an instance of PaymentMethodPublic from a dict
payment_method_public_from_dict = PaymentMethodPublic.from_dict(payment_method_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


