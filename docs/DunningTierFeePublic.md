# DunningTierFeePublic

Public representation of a per-currency tier fee.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**currency_code** | **str** |  | 
**fee_amount** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.dunning_tier_fee_public import DunningTierFeePublic

# TODO update the JSON string below
json = "{}"
# create an instance of DunningTierFeePublic from a JSON string
dunning_tier_fee_public_instance = DunningTierFeePublic.from_json(json)
# print the JSON string representation of the object
print(DunningTierFeePublic.to_json())

# convert the object into a dict
dunning_tier_fee_public_dict = dunning_tier_fee_public_instance.to_dict()
# create an instance of DunningTierFeePublic from a dict
dunning_tier_fee_public_from_dict = DunningTierFeePublic.from_dict(dunning_tier_fee_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


