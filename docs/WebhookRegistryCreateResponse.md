# WebhookRegistryCreateResponse

Webhook registry schema for creation response, including the secret.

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
**secret** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.webhook_registry_create_response import WebhookRegistryCreateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookRegistryCreateResponse from a JSON string
webhook_registry_create_response_instance = WebhookRegistryCreateResponse.from_json(json)
# print the JSON string representation of the object
print(WebhookRegistryCreateResponse.to_json())

# convert the object into a dict
webhook_registry_create_response_dict = webhook_registry_create_response_instance.to_dict()
# create an instance of WebhookRegistryCreateResponse from a dict
webhook_registry_create_response_from_dict = WebhookRegistryCreateResponse.from_dict(webhook_registry_create_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


