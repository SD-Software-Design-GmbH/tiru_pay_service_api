# CouponCategoryPublicExtended

Coupon category with the number of its coupons and availabilities.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**service_id** | **str** |  | 
**id** | **str** |  | 
**created_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**coupon_count** | **int** | Number of coupons in this category | [optional] [default to 0]
**availability_count** | **int** | Number of availabilities; coupons of a category without availabilities can&#39;t be applied | [optional] [default to 0]

## Example

```python
from tiru_pay_service_api.models.coupon_category_public_extended import CouponCategoryPublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of CouponCategoryPublicExtended from a JSON string
coupon_category_public_extended_instance = CouponCategoryPublicExtended.from_json(json)
# print the JSON string representation of the object
print(CouponCategoryPublicExtended.to_json())

# convert the object into a dict
coupon_category_public_extended_dict = coupon_category_public_extended_instance.to_dict()
# create an instance of CouponCategoryPublicExtended from a dict
coupon_category_public_extended_from_dict = CouponCategoryPublicExtended.from_dict(coupon_category_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


