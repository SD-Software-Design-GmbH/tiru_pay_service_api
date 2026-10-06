# PaygPlanPriceUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monthly_free_amount** | [**MonthlyFreeAmount**](MonthlyFreeAmount.md) |  | [optional] 
**limit_payg** | [**LimitPayg**](LimitPayg.md) |  | [optional] 
**monthly_free_units** | [**MonthlyFreeUnits**](MonthlyFreeUnits.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_price_update import PaygPlanPriceUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPriceUpdate from a JSON string
payg_plan_price_update_instance = PaygPlanPriceUpdate.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPriceUpdate.to_json())

# convert the object into a dict
payg_plan_price_update_dict = payg_plan_price_update_instance.to_dict()
# create an instance of PaygPlanPriceUpdate from a dict
payg_plan_price_update_from_dict = PaygPlanPriceUpdate.from_dict(payg_plan_price_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


