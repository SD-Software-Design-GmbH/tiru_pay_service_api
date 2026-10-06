# SubscriptionChangePreviewRequest

Request body for previewing a subscription up/downgrade and/or coupon change.  Omit new_article_id to preview a coupon-only change (like SwitchSubscriptionCouponRequest); include it (with new_extensions, if any) to preview an up/downgrade (like ChangeSubscriptionRequest), optionally together with a new coupon.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new_article_id** | **str** |  | [optional] 
**new_extensions** | [**List[ChangeSubscriptionExtension]**](ChangeSubscriptionExtension.md) |  | [optional] 
**coupon_code** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.subscription_change_preview_request import SubscriptionChangePreviewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionChangePreviewRequest from a JSON string
subscription_change_preview_request_instance = SubscriptionChangePreviewRequest.from_json(json)
# print the JSON string representation of the object
print(SubscriptionChangePreviewRequest.to_json())

# convert the object into a dict
subscription_change_preview_request_dict = subscription_change_preview_request_instance.to_dict()
# create an instance of SubscriptionChangePreviewRequest from a dict
subscription_change_preview_request_from_dict = SubscriptionChangePreviewRequest.from_dict(subscription_change_preview_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


