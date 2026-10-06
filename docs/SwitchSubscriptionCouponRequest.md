# SwitchSubscriptionCouponRequest

Request body for switching or removing a subscription's recurring coupon.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupon_code** | **str** | Code of the new recurring coupon to attach. Omit or null to remove the current coupon. Takes effect at the next renewal - no proration or immediate charge. | [optional] 

## Example

```python
from tiru_pay_service_api.models.switch_subscription_coupon_request import SwitchSubscriptionCouponRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SwitchSubscriptionCouponRequest from a JSON string
switch_subscription_coupon_request_instance = SwitchSubscriptionCouponRequest.from_json(json)
# print the JSON string representation of the object
print(SwitchSubscriptionCouponRequest.to_json())

# convert the object into a dict
switch_subscription_coupon_request_dict = switch_subscription_coupon_request_instance.to_dict()
# create an instance of SwitchSubscriptionCouponRequest from a dict
switch_subscription_coupon_request_from_dict = SwitchSubscriptionCouponRequest.from_dict(switch_subscription_coupon_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


