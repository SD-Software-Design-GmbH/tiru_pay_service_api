# PriceTierInput

A tier as sent in a request, its price limited to the precision prices are stored with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_quantity** | **int** | First quantity this tier applies to. The first tier starts at 1. | 
**price** | [**Price**](Price.md) |  | 

## Example

```python
from tiru_pay_service_api.models.price_tier_input import PriceTierInput

# TODO update the JSON string below
json = "{}"
# create an instance of PriceTierInput from a JSON string
price_tier_input_instance = PriceTierInput.from_json(json)
# print the JSON string representation of the object
print(PriceTierInput.to_json())

# convert the object into a dict
price_tier_input_dict = price_tier_input_instance.to_dict()
# create an instance of PriceTierInput from a dict
price_tier_input_from_dict = PriceTierInput.from_dict(price_tier_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


