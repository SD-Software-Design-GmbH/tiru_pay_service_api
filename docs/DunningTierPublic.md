# DunningTierPublic

Public representation of a dunning tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**tier_order** | **int** |  | 
**delay_days** | **int** |  | 
**fees** | [**List[DunningTierFeePublic]**](DunningTierFeePublic.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.dunning_tier_public import DunningTierPublic

# TODO update the JSON string below
json = "{}"
# create an instance of DunningTierPublic from a JSON string
dunning_tier_public_instance = DunningTierPublic.from_json(json)
# print the JSON string representation of the object
print(DunningTierPublic.to_json())

# convert the object into a dict
dunning_tier_public_dict = dunning_tier_public_instance.to_dict()
# create an instance of DunningTierPublic from a dict
dunning_tier_public_from_dict = DunningTierPublic.from_dict(dunning_tier_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


