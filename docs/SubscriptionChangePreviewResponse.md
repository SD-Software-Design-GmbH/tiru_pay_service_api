# SubscriptionChangePreviewResponse

Result of previewing a subscription up/downgrade and/or coupon change.  `possible` is False (with `issues` populated) if the combination cannot be applied - e.g. the target article isn't available in the customer's country, or the coupon doesn't apply. current_price/new_price are the raw article+extensions total (not coupon-adjusted), matching what change_subscription/schedule_subscription_change themselves compare.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**possible** | **bool** |  | 
**is_upgrade** | **bool** | True/False for an up/downgrade preview, null for a coupon-only preview. | [optional] 
**effective_at** | **datetime** | When the change would take effect - now for an upgrade, the scheduled downgrade date for a downgrade, the next renewal for a coupon-only change. | [optional] 
**current_price** | **str** |  | [optional] 
**current_price_gross** | **str** | the current_price including taxes (gross price). Taxes might not be available at this point, then they are assumed as 0%. | [optional] 
**new_price** | **str** |  | [optional] 
**new_price_gross** | **str** | the new_price including taxes (gross price). Taxes might not be available at this point, then they are assumed as 0%. | [optional] 
**coupon** | [**SubscriptionChangeCouponPreview**](SubscriptionChangeCouponPreview.md) |  | [optional] 
**issues** | [**List[SubscriptionChangePreviewIssue]**](SubscriptionChangePreviewIssue.md) |  | [optional] [default to []]
**pro_rata_refund** | **str** | On upgrade paths, we refund the remaining amount of the current subscription to the CreditBalance of the customer. The credit balance then is immediately applied to the new order. To calculate the first order total, you must substract new_price_gross - pro_rata_refund. | [optional] 
**pro_rata_refund_net** | **str** | pro_rata_refund without taxes (net amount). | [optional] 

## Example

```python
from tiru_pay_service_api.models.subscription_change_preview_response import SubscriptionChangePreviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionChangePreviewResponse from a JSON string
subscription_change_preview_response_instance = SubscriptionChangePreviewResponse.from_json(json)
# print the JSON string representation of the object
print(SubscriptionChangePreviewResponse.to_json())

# convert the object into a dict
subscription_change_preview_response_dict = subscription_change_preview_response_instance.to_dict()
# create an instance of SubscriptionChangePreviewResponse from a dict
subscription_change_preview_response_from_dict = SubscriptionChangePreviewResponse.from_dict(subscription_change_preview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


