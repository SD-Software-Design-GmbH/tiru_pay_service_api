# CouponValidateResponse

Helper class to respond to coupon validation requests

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**applicable** | **bool** |  | 
**reason** | **str** |  | [optional] 
**discount_percentage** | **str** |  | [optional] 
**discount_amount** | **str** |  | [optional] 
**discount_amount_is_gross** | **bool** |  | [optional] 
**currency_code** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_validate_response import CouponValidateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CouponValidateResponse from a JSON string
coupon_validate_response_instance = CouponValidateResponse.from_json(json)
# print the JSON string representation of the object
print(CouponValidateResponse.to_json())

# convert the object into a dict
coupon_validate_response_dict = coupon_validate_response_instance.to_dict()
# create an instance of CouponValidateResponse from a dict
coupon_validate_response_from_dict = CouponValidateResponse.from_dict(coupon_validate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


