# Webhook

Webhook schema. We always send this kind of object to receivers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** | The creation time of the webhook | [optional] 
**webhook_reason** | [**WebhookReason**](WebhookReason.md) | The reason for the webhook event | 
**service_id** | **str** | The ID of the service associated with the webhook event | 
**data** | **Dict[str, object]** | The raw data payload of the webhook | 
**relevant_id** | **str** | The relevant ID for the webhook event (e.g., payment ID) | 
**testmode** | **bool** | Whether the triggering record is testmode | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.webhook import Webhook

# TODO update the JSON string below
json = "{}"
# create an instance of Webhook from a JSON string
webhook_instance = Webhook.from_json(json)
# print the JSON string representation of the object
print(Webhook.to_json())

# convert the object into a dict
webhook_dict = webhook_instance.to_dict()
# create an instance of Webhook from a dict
webhook_from_dict = Webhook.from_dict(webhook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


