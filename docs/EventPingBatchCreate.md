# EventPingBatchCreate

A batch of events reported by a service.  Attributes:     events (list[EventPingCreate]): The events to record; all are recorded or none.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**events** | [**List[EventPingCreate]**](EventPingCreate.md) |  | 

## Example

```python
from tiru_pay_service_api.models.event_ping_batch_create import EventPingBatchCreate

# TODO update the JSON string below
json = "{}"
# create an instance of EventPingBatchCreate from a JSON string
event_ping_batch_create_instance = EventPingBatchCreate.from_json(json)
# print the JSON string representation of the object
print(EventPingBatchCreate.to_json())

# convert the object into a dict
event_ping_batch_create_dict = event_ping_batch_create_instance.to_dict()
# create an instance of EventPingBatchCreate from a dict
event_ping_batch_create_from_dict = EventPingBatchCreate.from_dict(event_ping_batch_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


