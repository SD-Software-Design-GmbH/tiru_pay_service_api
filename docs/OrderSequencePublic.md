# OrderSequencePublic

Schema for returning a representation of an OrderSequence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**next_sequence** | **int** |  | 
**service_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.order_sequence_public import OrderSequencePublic

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSequencePublic from a JSON string
order_sequence_public_instance = OrderSequencePublic.from_json(json)
# print the JSON string representation of the object
print(OrderSequencePublic.to_json())

# convert the object into a dict
order_sequence_public_dict = order_sequence_public_instance.to_dict()
# create an instance of OrderSequencePublic from a dict
order_sequence_public_from_dict = OrderSequencePublic.from_dict(order_sequence_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


