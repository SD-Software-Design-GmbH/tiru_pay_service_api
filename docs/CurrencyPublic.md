# CurrencyPublic

Schema for returning a currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | 
**symbol** | **str** |  | 
**minor_unit** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.currency_public import CurrencyPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CurrencyPublic from a JSON string
currency_public_instance = CurrencyPublic.from_json(json)
# print the JSON string representation of the object
print(CurrencyPublic.to_json())

# convert the object into a dict
currency_public_dict = currency_public_instance.to_dict()
# create an instance of CurrencyPublic from a dict
currency_public_from_dict = CurrencyPublic.from_dict(currency_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


