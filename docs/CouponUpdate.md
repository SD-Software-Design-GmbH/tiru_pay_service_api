# CouponUpdate

The CouponUpdate schema which is used to update an existing coupon. All fields are optional.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**valid_until** | **datetime** |  | [optional] 
**is_global** | **bool** |  | [optional] 
**coupon_category_id** | **str** |  | [optional] 
**max_redemptions** | **int** |  | [optional] 
**max_redemptions_per_subscription** | **int** |  | [optional] 
**first_order_only** | **bool** |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_update import CouponUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of CouponUpdate from a JSON string
coupon_update_instance = CouponUpdate.from_json(json)
# print the JSON string representation of the object
print(CouponUpdate.to_json())

# convert the object into a dict
coupon_update_dict = coupon_update_instance.to_dict()
# create an instance of CouponUpdate from a dict
coupon_update_from_dict = CouponUpdate.from_dict(coupon_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


