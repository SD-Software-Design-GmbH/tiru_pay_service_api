# WebhookRegistryUpdate

Webhook registry schema for updates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**is_test** | **bool** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.webhook_registry_update import WebhookRegistryUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookRegistryUpdate from a JSON string
webhook_registry_update_instance = WebhookRegistryUpdate.from_json(json)
# print the JSON string representation of the object
print(WebhookRegistryUpdate.to_json())

# convert the object into a dict
webhook_registry_update_dict = webhook_registry_update_instance.to_dict()
# create an instance of WebhookRegistryUpdate from a dict
webhook_registry_update_from_dict = WebhookRegistryUpdate.from_dict(webhook_registry_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


