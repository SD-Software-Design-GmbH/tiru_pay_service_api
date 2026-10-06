# SubscriptionPendingChangeExtensionLinkPublic

Public view of one extension line queued on a pending change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_extension_id** | **str** |  | 
**quantity** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.subscription_pending_change_extension_link_public import SubscriptionPendingChangeExtensionLinkPublic

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionPendingChangeExtensionLinkPublic from a JSON string
subscription_pending_change_extension_link_public_instance = SubscriptionPendingChangeExtensionLinkPublic.from_json(json)
# print the JSON string representation of the object
print(SubscriptionPendingChangeExtensionLinkPublic.to_json())

# convert the object into a dict
subscription_pending_change_extension_link_public_dict = subscription_pending_change_extension_link_public_instance.to_dict()
# create an instance of SubscriptionPendingChangeExtensionLinkPublic from a dict
subscription_pending_change_extension_link_public_from_dict = SubscriptionPendingChangeExtensionLinkPublic.from_dict(subscription_pending_change_extension_link_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


