# SubscriptionChangeCouponPreview

Coupon details for a previewed subscription change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupon_id** | **str** |  | 
**code** | **str** |  | 
**coupon_type** | [**CouponType**](CouponType.md) |  | 
**discount_percentage** | **str** |  | 
**discount_amount** | **str** |  | 
**discount_amount_is_gross** | **bool** |  | 
**valid_until** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.subscription_change_coupon_preview import SubscriptionChangeCouponPreview

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionChangeCouponPreview from a JSON string
subscription_change_coupon_preview_instance = SubscriptionChangeCouponPreview.from_json(json)
# print the JSON string representation of the object
print(SubscriptionChangeCouponPreview.to_json())

# convert the object into a dict
subscription_change_coupon_preview_dict = subscription_change_coupon_preview_instance.to_dict()
# create an instance of SubscriptionChangeCouponPreview from a dict
subscription_change_coupon_preview_from_dict = SubscriptionChangeCouponPreview.from_dict(subscription_change_coupon_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


