# WebhookRegistryCreate

Webhook registry schema for creation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the webhook. | 
**service_id** | **str** | The ID of the service this webhook is associated with. | 
**url** | **str** | The URL of the webhook endpoint. | 
**is_active** | **bool** | Whether the webhook is active or not. | [optional] [default to True]
**is_test** | **bool** | Whether this registry receives testmode events (True) or live events (False). Unrelated to WebhookReason.TEST, which is a one-off connectivity-check event sent directly to a single registry regardless of this flag. | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.webhook_registry_create import WebhookRegistryCreate

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookRegistryCreate from a JSON string
webhook_registry_create_instance = WebhookRegistryCreate.from_json(json)
# print the JSON string representation of the object
print(WebhookRegistryCreate.to_json())

# convert the object into a dict
webhook_registry_create_dict = webhook_registry_create_instance.to_dict()
# create an instance of WebhookRegistryCreate from a dict
webhook_registry_create_from_dict = WebhookRegistryCreate.from_dict(webhook_registry_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


