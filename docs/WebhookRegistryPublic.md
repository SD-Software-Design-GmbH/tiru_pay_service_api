# WebhookRegistryPublic

Public Webhook registry schema.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the webhook. | 
**service_id** | **str** |  | 
**url** | **str** |  | 
**is_active** | **bool** |  | 
**is_test** | **bool** | Whether this registry receives testmode events (True) or live events (False). Unrelated to WebhookReason.TEST, which is a one-off connectivity-check event sent directly to a single registry regardless of this flag. | [optional] [default to False]
**id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.webhook_registry_public import WebhookRegistryPublic

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookRegistryPublic from a JSON string
webhook_registry_public_instance = WebhookRegistryPublic.from_json(json)
# print the JSON string representation of the object
print(WebhookRegistryPublic.to_json())

# convert the object into a dict
webhook_registry_public_dict = webhook_registry_public_instance.to_dict()
# create an instance of WebhookRegistryPublic from a dict
webhook_registry_public_from_dict = WebhookRegistryPublic.from_dict(webhook_registry_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


