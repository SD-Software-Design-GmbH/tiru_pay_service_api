# NewPrice

The new net price per unit; shorthand for a single net tier. Exactly one of new_price, new_price_gross_amount, new_price_net_tiers or new_price_gross_tiers is required for price targets. Required (net-only) for payg_plan_price_item_id price targets and for MONTHLY_FREE_AMOUNT/LIMIT_PAYG/MONTHLY_FREE_UNITS condition targets, none of which have gross/net duality or tiers. Not used for UNIT_SCALE (see new_unit_scale).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.new_price import NewPrice

# TODO update the JSON string below
json = "{}"
# create an instance of NewPrice from a JSON string
new_price_instance = NewPrice.from_json(json)
# print the JSON string representation of the object
print(NewPrice.to_json())

# convert the object into a dict
new_price_dict = new_price_instance.to_dict()
# create an instance of NewPrice from a dict
new_price_from_dict = NewPrice.from_dict(new_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


