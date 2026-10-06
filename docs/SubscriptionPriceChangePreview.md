# SubscriptionPriceChangePreview

Per-subscription comparison of what the customer pays now vs. what they would pay after accepting a pending price change.  Only computed for ACTIVE subscriptions; paused/cancelled affected subscriptions appear in affected_subscriptions without a preview.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subscription_id** | **str** |  | 
**subscription_label** | **str** |  | [optional] 
**customer** | [**CustomerPublicLite**](CustomerPublicLite.md) | The customer who gets the features of the subscription | [optional] 
**currency** | **str** |  | 
**interval** | [**Interval**](Interval.md) |  | 
**current_price** | [**PriceAmount**](PriceAmount.md) |  | 
**new_price** | [**PriceAmount**](PriceAmount.md) |  | 
**effective_renewal_at** | **datetime** |  | 
**coupon_applied_to_new_price** | **bool** |  | [optional] [default to False]
**coupon_end** | [**CouponEndForecast**](CouponEndForecast.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.subscription_price_change_preview import SubscriptionPriceChangePreview

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionPriceChangePreview from a JSON string
subscription_price_change_preview_instance = SubscriptionPriceChangePreview.from_json(json)
# print the JSON string representation of the object
print(SubscriptionPriceChangePreview.to_json())

# convert the object into a dict
subscription_price_change_preview_dict = subscription_price_change_preview_instance.to_dict()
# create an instance of SubscriptionPriceChangePreview from a dict
subscription_price_change_preview_from_dict = SubscriptionPriceChangePreview.from_dict(subscription_price_change_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


