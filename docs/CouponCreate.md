# CouponCreate

The CouponCreate schema which is used to create a new coupon.  If coupon_category_id is provided, the coupon uses the availabilities defined in that category. Otherwise, it's a global coupon or availabilities must be added separately.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Code for the coupon. Must be unique per service. | 
**name** | **str** | Name of the coupon. | 
**description** | **str** | Description of the coupon. | [optional] 
**coupon_type** | [**CouponType**](CouponType.md) | Type of the coupon: percentage or amount. | [optional] 
**discount_percentage** | [**DiscountPercentage**](DiscountPercentage.md) |  | [optional] 
**discount_amount** | [**DiscountAmount**](DiscountAmount.md) |  | [optional] 
**discount_amount_is_gross** | **bool** | Whether discount_amount is a gross (tax-included) amount. B2C customers expect discounts on the gross price they see, while B2B customers expect them on the net price (default: False, i.e. net). Only meaningful for AMOUNT coupons | [optional] [default to False]
**min_order_amount** | [**MinOrderAmount**](MinOrderAmount.md) |  | [optional] 
**valid_from** | **datetime** | The date and time from which the coupon is valid. | [optional] 
**valid_until** | **datetime** | The date and time until which the coupon is valid (optional). | [optional] 
**is_global** | **bool** | Whether the coupon is global (applies to all articles in the service). If true, no CouponCategory is needed. | [optional] [default to False]
**max_redemptions** | **int** | Maximum number of times this coupon can be redeemed (optional). | [optional] 
**first_order_only** | **bool** | Whether the coupon can only be used on a customer&#39;s first order. | [optional] [default to False]
**recurring_discount** | **bool** | Whether the coupon discount gets applied to recurring orders. | [optional] [default to False]
**max_redemptions_per_subscription** | **int** | Maximum number of times this coupon is applied per subscription before it stops being applied. Only valid for recurring coupons. | [optional] 
**currency_code** | **str** | ISO 4217 currency code. Required for AMOUNT coupons; NULL for PERCENTAGE coupons. | [optional] 
**service_id** | **str** |  | 
**coupon_category_id** | **str** |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_create import CouponCreate

# TODO update the JSON string below
json = "{}"
# create an instance of CouponCreate from a JSON string
coupon_create_instance = CouponCreate.from_json(json)
# print the JSON string representation of the object
print(CouponCreate.to_json())

# convert the object into a dict
coupon_create_dict = coupon_create_instance.to_dict()
# create an instance of CouponCreate from a dict
coupon_create_from_dict = CouponCreate.from_dict(coupon_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


