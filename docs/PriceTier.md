# PriceTier

One tier of a price table: the price per unit from a quantity on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_quantity** | **int** | First quantity this tier applies to. The first tier starts at 1. | 
**price** | **str** | Price per unit within this tier. | 

## Example

```python
from tiru_pay_service_api.models.price_tier import PriceTier

# TODO update the JSON string below
json = "{}"
# create an instance of PriceTier from a JSON string
price_tier_instance = PriceTier.from_json(json)
# print the JSON string representation of the object
print(PriceTier.to_json())

# convert the object into a dict
price_tier_dict = price_tier_instance.to_dict()
# create an instance of PriceTier from a dict
price_tier_from_dict = PriceTier.from_dict(price_tier_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


