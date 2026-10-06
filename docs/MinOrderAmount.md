# MinOrderAmount

Minimum order amount required to apply the coupon (optional).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.min_order_amount import MinOrderAmount

# TODO update the JSON string below
json = "{}"
# create an instance of MinOrderAmount from a JSON string
min_order_amount_instance = MinOrderAmount.from_json(json)
# print the JSON string representation of the object
print(MinOrderAmount.to_json())

# convert the object into a dict
min_order_amount_dict = min_order_amount_instance.to_dict()
# create an instance of MinOrderAmount from a dict
min_order_amount_from_dict = MinOrderAmount.from_dict(min_order_amount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


