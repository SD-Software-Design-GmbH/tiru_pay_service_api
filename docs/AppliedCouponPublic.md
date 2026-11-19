# AppliedCouponPublic

Schema for returning an applied coupon.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**coupon_id** | **str** |  | 
**coupon** | [**CouponPublic**](CouponPublic.md) |  | [optional] 
**order_id** | **str** |  | 
**user_id** | **str** |  | [optional] 
**service_id** | **str** |  | 
**applied_at** | **datetime** |  | 
**discount_percentage_at_usage** | **str** |  | [optional] 
**discount_amount_at_usage** | **str** |  | [optional] 
**discount_amount_is_gross_at_usage** | **bool** |  | [optional] 
**total_discount_granted** | **str** |  | 
**order_position_sort_order** | [**OrderPositionSortOrder**](OrderPositionSortOrder.md) | Order in which positions drew on a unit_limitation when the discount was calculated. | [optional] 
**has_unit_limitation** | **bool** | True if the coupon caps how many units it discounts, so order_position_sort_order matters. | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.applied_coupon_public import AppliedCouponPublic

# TODO update the JSON string below
json = "{}"
# create an instance of AppliedCouponPublic from a JSON string
applied_coupon_public_instance = AppliedCouponPublic.from_json(json)
# print the JSON string representation of the object
print(AppliedCouponPublic.to_json())

# convert the object into a dict
applied_coupon_public_dict = applied_coupon_public_instance.to_dict()
# create an instance of AppliedCouponPublic from a dict
applied_coupon_public_from_dict = AppliedCouponPublic.from_dict(applied_coupon_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


