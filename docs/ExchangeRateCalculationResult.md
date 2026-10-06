# ExchangeRateCalculationResult

Exchange Rates Calculation Result

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **datetime** |  | 
**notice** | **str** |  | [optional] [default to 'Exchange Rates are subject to change. All information and calculation is provided without warranty. ']
**value** | **str** |  | 
**value_currency** | **str** |  | 
**result** | **str** |  | 
**result_currency** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.exchange_rate_calculation_result import ExchangeRateCalculationResult

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeRateCalculationResult from a JSON string
exchange_rate_calculation_result_instance = ExchangeRateCalculationResult.from_json(json)
# print the JSON string representation of the object
print(ExchangeRateCalculationResult.to_json())

# convert the object into a dict
exchange_rate_calculation_result_dict = exchange_rate_calculation_result_instance.to_dict()
# create an instance of ExchangeRateCalculationResult from a dict
exchange_rate_calculation_result_from_dict = ExchangeRateCalculationResult.from_dict(exchange_rate_calculation_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


