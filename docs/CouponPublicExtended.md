# CouponPublicExtended

The CouponPublicExtended schema contains information on usage of coupons.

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
**coupon_id** | **str** |  | 
**service_id** | **str** |  | 
**code** | **str** |  | 
**is_global** | **bool** |  | 
**coupon_category_id** | **str** |  | [optional] 
**min_order_amount** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**redemptions_count** | **int** | Number of times this coupon has been redeemed. | [optional] [default to 0]
**has_unit_limitation** | **bool** | True if an availability caps how many units the coupon discounts. | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.coupon_public_extended import CouponPublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of CouponPublicExtended from a JSON string
coupon_public_extended_instance = CouponPublicExtended.from_json(json)
# print the JSON string representation of the object
print(CouponPublicExtended.to_json())

# convert the object into a dict
coupon_public_extended_dict = coupon_public_extended_instance.to_dict()
# create an instance of CouponPublicExtended from a dict
coupon_public_extended_from_dict = CouponPublicExtended.from_dict(coupon_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


