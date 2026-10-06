# WebhookLogPublic

Public schema for webhook logs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**webhook_registry_id** | **str** |  | 
**payload** | **Dict[str, object]** |  | 
**response_status** | **int** |  | 
**response_body** | **str** |  | 
**request_header** | **Dict[str, object]** | The headers sent in the webhook request. | 
**response_header** | **Dict[str, object]** | The headers sent in the webhook request. | 
**attempt_number** | **int** |  | 
**next_retry_at** | **datetime** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.webhook_log_public import WebhookLogPublic

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookLogPublic from a JSON string
webhook_log_public_instance = WebhookLogPublic.from_json(json)
# print the JSON string representation of the object
print(WebhookLogPublic.to_json())

# convert the object into a dict
webhook_log_public_dict = webhook_log_public_instance.to_dict()
# create an instance of WebhookLogPublic from a dict
webhook_log_public_from_dict = WebhookLogPublic.from_dict(webhook_log_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


