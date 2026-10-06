# TaxPaymentByCountry

Tax payment details for a specific country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** | Code of the country | 
**country_name** | **str** | Name of the country | 
**net_payment** | **str** | Net amount to pay (positive) or receive (negative) for this country | 
**taxes_to_pay** | **str** | Sum of RECEIVED_OUTSTANDING + RECEIVED_FINALIZED for this country (always positive) | 
**credits_to_offset** | **str** | Sum of all refunds/revocations to offset for this country (always positive) | 

## Example

```python
from tiru_pay_service_api.models.tax_payment_by_country import TaxPaymentByCountry

# TODO update the JSON string below
json = "{}"
# create an instance of TaxPaymentByCountry from a JSON string
tax_payment_by_country_instance = TaxPaymentByCountry.from_json(json)
# print the JSON string representation of the object
print(TaxPaymentByCountry.to_json())

# convert the object into a dict
tax_payment_by_country_dict = tax_payment_by_country_instance.to_dict()
# create an instance of TaxPaymentByCountry from a dict
tax_payment_by_country_from_dict = TaxPaymentByCountry.from_dict(tax_payment_by_country_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


