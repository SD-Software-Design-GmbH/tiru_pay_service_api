# SubscriptionChangePreviewIssue

One reason a previewed subscription change is not possible.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.subscription_change_preview_issue import SubscriptionChangePreviewIssue

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionChangePreviewIssue from a JSON string
subscription_change_preview_issue_instance = SubscriptionChangePreviewIssue.from_json(json)
# print the JSON string representation of the object
print(SubscriptionChangePreviewIssue.to_json())

# convert the object into a dict
subscription_change_preview_issue_dict = subscription_change_preview_issue_instance.to_dict()
# create an instance of SubscriptionChangePreviewIssue from a dict
subscription_change_preview_issue_from_dict = SubscriptionChangePreviewIssue.from_dict(subscription_change_preview_issue_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


