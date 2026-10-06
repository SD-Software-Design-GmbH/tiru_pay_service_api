# CouponAvailabilityInput

Input DTO for specifying an availability in create/update payloads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**article_category_id** | **str** |  | [optional] 
**inherit** | **bool** |  | [optional] [default to True]
**unit_limitation** | **int** |  | [optional] [default to 0]

## Example

```python
from tiru_pay_service_api.models.coupon_availability_input import CouponAvailabilityInput

# TODO update the JSON string below
json = "{}"
# create an instance of CouponAvailabilityInput from a JSON string
coupon_availability_input_instance = CouponAvailabilityInput.from_json(json)
# print the JSON string representation of the object
print(CouponAvailabilityInput.to_json())

# convert the object into a dict
coupon_availability_input_dict = coupon_availability_input_instance.to_dict()
# create an instance of CouponAvailabilityInput from a dict
coupon_availability_input_from_dict = CouponAvailabilityInput.from_dict(coupon_availability_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


