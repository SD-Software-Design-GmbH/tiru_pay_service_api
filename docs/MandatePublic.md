# MandatePublic

Schema for returning a Mandate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**customer_id** | **str** |  | 
**service_id** | **str** |  | 
**partner** | [**PaymentPartner**](PaymentPartner.md) |  | 
**payment_method_id** | **str** |  | 
**status** | [**MandateStatus**](MandateStatus.md) |  | 
**created_at** | **datetime** |  | 
**revoked_at** | **datetime** |  | 
**payment_method** | [**PaymentMethodPublic**](PaymentMethodPublic.md) |  | [optional] 
**testmode** | **bool** |  | 
**partner_mandate_id** | **str** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.mandate_public import MandatePublic

# TODO update the JSON string below
json = "{}"
# create an instance of MandatePublic from a JSON string
mandate_public_instance = MandatePublic.from_json(json)
# print the JSON string representation of the object
print(MandatePublic.to_json())

# convert the object into a dict
mandate_public_dict = mandate_public_instance.to_dict()
# create an instance of MandatePublic from a dict
mandate_public_from_dict = MandatePublic.from_dict(mandate_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


