# PaymentPublicLite

Schema for returning a lightweight representation of a Payment.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**order_id** | **str** |  | 
**payment_method_id** | **str** |  | 
**mandate_id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**testmode** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.payment_public_lite import PaymentPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentPublicLite from a JSON string
payment_public_lite_instance = PaymentPublicLite.from_json(json)
# print the JSON string representation of the object
print(PaymentPublicLite.to_json())

# convert the object into a dict
payment_public_lite_dict = payment_public_lite_instance.to_dict()
# create an instance of PaymentPublicLite from a dict
payment_public_lite_from_dict = PaymentPublicLite.from_dict(payment_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


