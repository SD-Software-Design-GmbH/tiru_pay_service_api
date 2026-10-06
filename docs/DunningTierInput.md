# DunningTierInput

Input for a single dunning tier within a policy create/update.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier_order** | **int** |  | 
**delay_days** | **int** |  | 
**fees** | [**List[DunningTierFeeInput]**](DunningTierFeeInput.md) | Per-currency fee for this tier. Empty &#x3D; no fee charged when this tier fires (dunning without extra cost is a valid choice). | [optional] 

## Example

```python
from tiru_pay_service_api.models.dunning_tier_input import DunningTierInput

# TODO update the JSON string below
json = "{}"
# create an instance of DunningTierInput from a JSON string
dunning_tier_input_instance = DunningTierInput.from_json(json)
# print the JSON string representation of the object
print(DunningTierInput.to_json())

# convert the object into a dict
dunning_tier_input_dict = dunning_tier_input_instance.to_dict()
# create an instance of DunningTierInput from a dict
dunning_tier_input_from_dict = DunningTierInput.from_dict(dunning_tier_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


