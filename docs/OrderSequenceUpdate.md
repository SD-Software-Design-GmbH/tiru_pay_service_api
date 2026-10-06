# OrderSequenceUpdate

Schema for updating an OrderSequence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next_sequence** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.order_sequence_update import OrderSequenceUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSequenceUpdate from a JSON string
order_sequence_update_instance = OrderSequenceUpdate.from_json(json)
# print the JSON string representation of the object
print(OrderSequenceUpdate.to_json())

# convert the object into a dict
order_sequence_update_dict = order_sequence_update_instance.to_dict()
# create an instance of OrderSequenceUpdate from a dict
order_sequence_update_from_dict = OrderSequenceUpdate.from_dict(order_sequence_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


