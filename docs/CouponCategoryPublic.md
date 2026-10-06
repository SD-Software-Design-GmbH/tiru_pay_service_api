# CouponCategoryPublic

Schema for returning a coupon category.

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

## Example

```python
from tiru_pay_service_api.models.coupon_category_public import CouponCategoryPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CouponCategoryPublic from a JSON string
coupon_category_public_instance = CouponCategoryPublic.from_json(json)
# print the JSON string representation of the object
print(CouponCategoryPublic.to_json())

# convert the object into a dict
coupon_category_public_dict = coupon_category_public_instance.to_dict()
# create an instance of CouponCategoryPublic from a dict
coupon_category_public_from_dict = CouponCategoryPublic.from_dict(coupon_category_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


