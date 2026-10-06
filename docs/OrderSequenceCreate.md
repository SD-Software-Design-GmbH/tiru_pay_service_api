# OrderSequenceCreate

Schema for creating an OrderSequence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next_sequence** | **int** |  | [optional] [default to 1]

## Example

```python
from tiru_pay_service_api.models.order_sequence_create import OrderSequenceCreate

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSequenceCreate from a JSON string
order_sequence_create_instance = OrderSequenceCreate.from_json(json)
# print the JSON string representation of the object
print(OrderSequenceCreate.to_json())

# convert the object into a dict
order_sequence_create_dict = order_sequence_create_instance.to_dict()
# create an instance of OrderSequenceCreate from a dict
order_sequence_create_from_dict = OrderSequenceCreate.from_dict(order_sequence_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


