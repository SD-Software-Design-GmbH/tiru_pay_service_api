# EventPingPublic

A recorded event.  Attributes:     id (str): Unique id of the ping.     service_id (str): The service that reported it.     customer_id (str | None): The customer; None once the customer was anonymized.     user_id (str | None): The user who triggered it; None once the user was anonymized.     event_type_id (str): Id of the event type.     occurred_at (datetime): When the event happened.     created_at (datetime): When the ping was recorded.     testmode (bool): True if the customer is a test-mode customer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**service_id** | **str** |  | 
**customer_id** | **str** |  | 
**user_id** | **str** |  | 
**event_type_id** | **str** |  | 
**occurred_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**testmode** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.event_ping_public import EventPingPublic

# TODO update the JSON string below
json = "{}"
# create an instance of EventPingPublic from a JSON string
event_ping_public_instance = EventPingPublic.from_json(json)
# print the JSON string representation of the object
print(EventPingPublic.to_json())

# convert the object into a dict
event_ping_public_dict = event_ping_public_instance.to_dict()
# create an instance of EventPingPublic from a dict
event_ping_public_from_dict = EventPingPublic.from_dict(event_ping_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


