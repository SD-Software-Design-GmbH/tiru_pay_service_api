# CouponValidateRequest

Helper class to verify Coupons

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** |  | 
**order_id** | **str** |  | 
**user_id** | **str** |  | [optional] 
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**article_category_id** | **str** |  | [optional] 
**order_sum** | [**OrderSum**](OrderSum.md) |  | [optional] 
**currency_code** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.coupon_validate_request import CouponValidateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CouponValidateRequest from a JSON string
coupon_validate_request_instance = CouponValidateRequest.from_json(json)
# print the JSON string representation of the object
print(CouponValidateRequest.to_json())

# convert the object into a dict
coupon_validate_request_dict = coupon_validate_request_instance.to_dict()
# create an instance of CouponValidateRequest from a dict
coupon_validate_request_from_dict = CouponValidateRequest.from_dict(coupon_validate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


