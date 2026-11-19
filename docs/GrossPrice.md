# GrossPrice

Gross (tax-included) price per unit. Shorthand for a single gross tier starting at quantity 1.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.gross_price import GrossPrice

# TODO update the JSON string below
json = "{}"
# create an instance of GrossPrice from a JSON string
gross_price_instance = GrossPrice.from_json(json)
# print the JSON string representation of the object
print(GrossPrice.to_json())

# convert the object into a dict
gross_price_dict = gross_price_instance.to_dict()
# create an instance of GrossPrice from a dict
gross_price_from_dict = GrossPrice.from_dict(gross_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


