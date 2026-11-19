# UnitPriceAfterTrial

Trial orders only: net unit price per period once the Trial continues as a paid plan. Leave empty to charge the catalog price.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.unit_price_after_trial import UnitPriceAfterTrial

# TODO update the JSON string below
json = "{}"
# create an instance of UnitPriceAfterTrial from a JSON string
unit_price_after_trial_instance = UnitPriceAfterTrial.from_json(json)
# print the JSON string representation of the object
print(UnitPriceAfterTrial.to_json())

# convert the object into a dict
unit_price_after_trial_dict = unit_price_after_trial_instance.to_dict()
# create an instance of UnitPriceAfterTrial from a dict
unit_price_after_trial_from_dict = UnitPriceAfterTrial.from_dict(unit_price_after_trial_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


