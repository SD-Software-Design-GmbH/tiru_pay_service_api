# PaygPlanPriceCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monthly_free_amount** | [**MonthlyFreeAmount**](MonthlyFreeAmount.md) |  | [optional] 
**limit_payg** | [**LimitPayg**](LimitPayg.md) |  | [optional] 
**monthly_free_units** | [**MonthlyFreeUnits**](MonthlyFreeUnits.md) |  | [optional] 
**country_code** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.payg_plan_price_create import PaygPlanPriceCreate

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPriceCreate from a JSON string
payg_plan_price_create_instance = PaygPlanPriceCreate.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPriceCreate.to_json())

# convert the object into a dict
payg_plan_price_create_dict = payg_plan_price_create_instance.to_dict()
# create an instance of PaygPlanPriceCreate from a dict
payg_plan_price_create_from_dict = PaygPlanPriceCreate.from_dict(payg_plan_price_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


