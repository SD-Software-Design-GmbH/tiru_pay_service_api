# CouponPublicLite

The CouponPublicLite schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | 
**coupon_type** | [**CouponType**](CouponType.md) |  | 
**discount_percentage** | **str** |  | 
**discount_amount** | **str** |  | 
**discount_amount_is_gross** | **bool** |  | 
**currency_code** | **str** |  | 
**valid_from** | **datetime** |  | 
**valid_until** | **datetime** |  | 
**recurring_discount** | **bool** |  | 
**max_redemptions** | **int** |  | [optional] 
**first_order_only** | **bool** |  | 
**max_redemptions_per_subscription** | **int** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_public_lite import CouponPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of CouponPublicLite from a JSON string
coupon_public_lite_instance = CouponPublicLite.from_json(json)
# print the JSON string representation of the object
print(CouponPublicLite.to_json())

# convert the object into a dict
coupon_public_lite_dict = coupon_public_lite_instance.to_dict()
# create an instance of CouponPublicLite from a dict
coupon_public_lite_from_dict = CouponPublicLite.from_dict(coupon_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


