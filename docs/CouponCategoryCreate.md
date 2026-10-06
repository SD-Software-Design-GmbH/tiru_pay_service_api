# CouponCategoryCreate

Schema for creating a coupon category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**service_id** | **str** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_category_create import CouponCategoryCreate

# TODO update the JSON string below
json = "{}"
# create an instance of CouponCategoryCreate from a JSON string
coupon_category_create_instance = CouponCategoryCreate.from_json(json)
# print the JSON string representation of the object
print(CouponCategoryCreate.to_json())

# convert the object into a dict
coupon_category_create_dict = coupon_category_create_instance.to_dict()
# create an instance of CouponCategoryCreate from a dict
coupon_category_create_from_dict = CouponCategoryCreate.from_dict(coupon_category_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


