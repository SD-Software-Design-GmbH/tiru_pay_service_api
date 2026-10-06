# CouponCategoryUpdate

Schema for updating a coupon category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_category_update import CouponCategoryUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of CouponCategoryUpdate from a JSON string
coupon_category_update_instance = CouponCategoryUpdate.from_json(json)
# print the JSON string representation of the object
print(CouponCategoryUpdate.to_json())

# convert the object into a dict
coupon_category_update_dict = coupon_category_update_instance.to_dict()
# create an instance of CouponCategoryUpdate from a dict
coupon_category_update_from_dict = CouponCategoryUpdate.from_dict(coupon_category_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


