# PriceTierOutput

One tier of a price table: the price per unit from a quantity on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_quantity** | **int** | First quantity this tier applies to. The first tier starts at 1. | 
**price** | **str** | Price per unit within this tier. | 

## Example

```python
from tiru_pay_service_api.models.price_tier_output import PriceTierOutput

# TODO update the JSON string below
json = "{}"
# create an instance of PriceTierOutput from a JSON string
price_tier_output_instance = PriceTierOutput.from_json(json)
# print the JSON string representation of the object
print(PriceTierOutput.to_json())

# convert the object into a dict
price_tier_output_dict = price_tier_output_instance.to_dict()
# create an instance of PriceTierOutput from a dict
price_tier_output_from_dict = PriceTierOutput.from_dict(price_tier_output_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


