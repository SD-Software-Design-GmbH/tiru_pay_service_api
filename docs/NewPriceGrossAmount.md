# NewPriceGrossAmount

The new gross (tax-included) price per unit; shorthand for a single gross tier. Only valid for article_id/article_extension_id/article_availability_id targets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.new_price_gross_amount import NewPriceGrossAmount

# TODO update the JSON string below
json = "{}"
# create an instance of NewPriceGrossAmount from a JSON string
new_price_gross_amount_instance = NewPriceGrossAmount.from_json(json)
# print the JSON string representation of the object
print(NewPriceGrossAmount.to_json())

# convert the object into a dict
new_price_gross_amount_dict = new_price_gross_amount_instance.to_dict()
# create an instance of NewPriceGrossAmount from a dict
new_price_gross_amount_from_dict = NewPriceGrossAmount.from_dict(new_price_gross_amount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


