# CouponAvailabilityPublic

Public schema for CouponAvailability.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**coupon_category_id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**article_category_id** | **str** |  | 
**inherit** | **bool** |  | [optional] [default to True]
**article** | [**Article**](Article.md) |  | [optional] 
**article_extension** | [**ArticleExtension**](ArticleExtension.md) |  | [optional] 
**article_category** | [**ArticleCategory**](ArticleCategory.md) |  | [optional] 
**unit_limitation** | **int** |  | [optional] [default to 0]
**parent_article_name** | **str** | Name of the extension&#39;s article, for extension availabilities | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_availability_public import CouponAvailabilityPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CouponAvailabilityPublic from a JSON string
coupon_availability_public_instance = CouponAvailabilityPublic.from_json(json)
# print the JSON string representation of the object
print(CouponAvailabilityPublic.to_json())

# convert the object into a dict
coupon_availability_public_dict = coupon_availability_public_instance.to_dict()
# create an instance of CouponAvailabilityPublic from a dict
coupon_availability_public_from_dict = CouponAvailabilityPublic.from_dict(coupon_availability_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


