# CouponPublic

The CouponPublic schema which is returned to the client.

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

## Example

```python
from tiru_pay_service_api.models.coupon_public import CouponPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CouponPublic from a JSON string
coupon_public_instance = CouponPublic.from_json(json)
# print the JSON string representation of the object
print(CouponPublic.to_json())

# convert the object into a dict
coupon_public_dict = coupon_public_instance.to_dict()
# create an instance of CouponPublic from a dict
coupon_public_from_dict = CouponPublic.from_dict(coupon_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


