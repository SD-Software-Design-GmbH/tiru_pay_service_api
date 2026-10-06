# TaxPaymentCalculationResponse

Response schema for calculate_next_tax_payment function.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**by_country** | [**List[TaxPaymentByCountry]**](TaxPaymentByCountry.md) | Tax payment details grouped by country | 

## Example

```python
from tiru_pay_service_api.models.tax_payment_calculation_response import TaxPaymentCalculationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TaxPaymentCalculationResponse from a JSON string
tax_payment_calculation_response_instance = TaxPaymentCalculationResponse.from_json(json)
# print the JSON string representation of the object
print(TaxPaymentCalculationResponse.to_json())

# convert the object into a dict
tax_payment_calculation_response_dict = tax_payment_calculation_response_instance.to_dict()
# create an instance of TaxPaymentCalculationResponse from a dict
tax_payment_calculation_response_from_dict = TaxPaymentCalculationResponse.from_dict(tax_payment_calculation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


