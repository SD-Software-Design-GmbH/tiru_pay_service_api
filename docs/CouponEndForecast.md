# CouponEndForecast

Forecast of when a subscription's coupon stops applying and what the customer pays afterwards (at the new prices, without the coupon).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupon_id** | **str** |  | 
**coupon_name** | **str** |  | [optional] 
**coupon_code** | **str** |  | 
**reason** | [**CouponEndReason**](CouponEndReason.md) |  | 
**last_discounted_renewal_at** | **datetime** |  | 
**first_undiscounted_renewal_at** | **datetime** |  | 
**price_after_coupon_end** | [**PriceAmount**](PriceAmount.md) |  | 

## Example

```python
from tiru_pay_service_api.models.coupon_end_forecast import CouponEndForecast

# TODO update the JSON string below
json = "{}"
# create an instance of CouponEndForecast from a JSON string
coupon_end_forecast_instance = CouponEndForecast.from_json(json)
# print the JSON string representation of the object
print(CouponEndForecast.to_json())

# convert the object into a dict
coupon_end_forecast_dict = coupon_end_forecast_instance.to_dict()
# create an instance of CouponEndForecast from a dict
coupon_end_forecast_from_dict = CouponEndForecast.from_dict(coupon_end_forecast_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


