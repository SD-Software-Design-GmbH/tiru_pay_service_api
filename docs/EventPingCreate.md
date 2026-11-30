# EventPingCreate

One event reported by a service: what a customer or user did, and when.  At least one of customer_id and user_id is required. A user alone stands for their customer, if they have exactly one in the service.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_id** | **str** | The customer; optional if user_id is given | [optional] 
**user_id** | **str** | The user who triggered it; must be linked to the customer | [optional] 
**event_type** | **str** | The event type&#39;s key, e.g. &#x60;login&#x60; | 
**occurred_at** | **datetime** | When it happened; now if omitted | [optional] 

## Example

```python
from tiru_pay_service_api.models.event_ping_create import EventPingCreate

# TODO update the JSON string below
json = "{}"
# create an instance of EventPingCreate from a JSON string
event_ping_create_instance = EventPingCreate.from_json(json)
# print the JSON string representation of the object
print(EventPingCreate.to_json())

# convert the object into a dict
event_ping_create_dict = event_ping_create_instance.to_dict()
# create an instance of EventPingCreate from a dict
event_ping_create_from_dict = EventPingCreate.from_dict(event_ping_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


