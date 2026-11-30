# EventPingBatchResult

Outcome of a batch of reported events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **int** | Number of pings recorded | 

## Example

```python
from tiru_pay_service_api.models.event_ping_batch_result import EventPingBatchResult

# TODO update the JSON string below
json = "{}"
# create an instance of EventPingBatchResult from a JSON string
event_ping_batch_result_instance = EventPingBatchResult.from_json(json)
# print the JSON string representation of the object
print(EventPingBatchResult.to_json())

# convert the object into a dict
event_ping_batch_result_dict = event_ping_batch_result_instance.to_dict()
# create an instance of EventPingBatchResult from a dict
event_ping_batch_result_from_dict = EventPingBatchResult.from_dict(event_ping_batch_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


