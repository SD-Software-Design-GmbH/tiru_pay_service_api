# DunningPolicyPublic

Public representation of a dunning policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**service_id** | **str** |  | 
**is_active** | **bool** |  | 
**tiers** | [**List[DunningTierPublic]**](DunningTierPublic.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.dunning_policy_public import DunningPolicyPublic

# TODO update the JSON string below
json = "{}"
# create an instance of DunningPolicyPublic from a JSON string
dunning_policy_public_instance = DunningPolicyPublic.from_json(json)
# print the JSON string representation of the object
print(DunningPolicyPublic.to_json())

# convert the object into a dict
dunning_policy_public_dict = dunning_policy_public_instance.to_dict()
# create an instance of DunningPolicyPublic from a dict
dunning_policy_public_from_dict = DunningPolicyPublic.from_dict(dunning_policy_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


