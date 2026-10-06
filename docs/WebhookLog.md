# WebhookLog

Webhook log model for the database.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**webhook_registry_id** | **str** | The ID of the webhook this log entry is associated with. | 
**payload** | **Dict[str, object]** | The payload sent to the webhook endpoint. | 
**response_status** | **int** | The HTTP status code received from the webhook endpoint. | 
**response_body** | **str** | The response body received from the webhook endpoint. | [optional] 
**request_header** | **Dict[str, object]** | The headers sent in the webhook request. | [optional] 
**response_header** | **Dict[str, object]** | The headers sent in the webhook request. | [optional] 
**attempt_number** | **int** | 1-based attempt count for this delivery chain. The initial send is attempt 1. | [optional] [default to 1]
**next_retry_at** | **datetime** | When the next retry is due. Null if delivered, permanently failed after the last retry, or dropped as superseded by a newer successful delivery for the same object. | [optional] 
**webhook_key** | **str** | Dedup key for &#39;the same object&#39; (reason + service + relevant id), matching Webhook.get_webhook_key(). Used to find out whether a newer delivery for the same object already succeeded before resending a stale retry. | 
**first_attempted_at** | **datetime** | When this delivery chain first started trying. Equal to created_at for attempt 1, and copied forward unchanged on every retry row of the same chain. | 
**id** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.webhook_log import WebhookLog

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookLog from a JSON string
webhook_log_instance = WebhookLog.from_json(json)
# print the JSON string representation of the object
print(WebhookLog.to_json())

# convert the object into a dict
webhook_log_dict = webhook_log_instance.to_dict()
# create an instance of WebhookLog from a dict
webhook_log_from_dict = WebhookLog.from_dict(webhook_log_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


