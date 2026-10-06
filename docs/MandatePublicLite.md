# MandatePublicLite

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
**payment_method** | [**PaymentMethodPublicLite**](PaymentMethodPublicLite.md) |  | [optional] 
**testmode** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.mandate_public_lite import MandatePublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of MandatePublicLite from a JSON string
mandate_public_lite_instance = MandatePublicLite.from_json(json)
# print the JSON string representation of the object
print(MandatePublicLite.to_json())

# convert the object into a dict
mandate_public_lite_dict = mandate_public_lite_instance.to_dict()
# create an instance of MandatePublicLite from a dict
mandate_public_lite_from_dict = MandatePublicLite.from_dict(mandate_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


