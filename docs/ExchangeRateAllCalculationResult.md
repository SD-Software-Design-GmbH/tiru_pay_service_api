# ExchangeRateAllCalculationResult

Exchange Rates All Calculation Result

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **datetime** |  | 
**notice** | **str** |  | [optional] [default to 'Exchange Rates are subject to change. All information and calculation is provided without warranty. ']
**value** | **str** |  | 
**value_currency** | **str** |  | 
**results** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.exchange_rate_all_calculation_result import ExchangeRateAllCalculationResult

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeRateAllCalculationResult from a JSON string
exchange_rate_all_calculation_result_instance = ExchangeRateAllCalculationResult.from_json(json)
# print the JSON string representation of the object
print(ExchangeRateAllCalculationResult.to_json())

# convert the object into a dict
exchange_rate_all_calculation_result_dict = exchange_rate_all_calculation_result_instance.to_dict()
# create an instance of ExchangeRateAllCalculationResult from a dict
exchange_rate_all_calculation_result_from_dict = ExchangeRateAllCalculationResult.from_dict(exchange_rate_all_calculation_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


