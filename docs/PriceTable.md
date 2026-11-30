# PriceTable

A complete price: tiers, billing mode and whether the prices are gross.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tiers** | [**List[PriceTier]**](PriceTier.md) |  | 
**mode** | [**PriceTierMode**](PriceTierMode.md) |  | [optional] 
**is_gross** | **bool** |  | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.price_table import PriceTable

# TODO update the JSON string below
json = "{}"
# create an instance of PriceTable from a JSON string
price_table_instance = PriceTable.from_json(json)
# print the JSON string representation of the object
print(PriceTable.to_json())

# convert the object into a dict
price_table_dict = price_table_instance.to_dict()
# create an instance of PriceTable from a dict
price_table_from_dict = PriceTable.from_dict(price_table_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


