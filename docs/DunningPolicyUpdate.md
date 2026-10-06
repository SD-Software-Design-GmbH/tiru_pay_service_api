# DunningPolicyUpdate

Schema for updating a service's dunning policy, including its tier ladder.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_active** | **bool** |  | [optional] 
**tiers** | [**List[DunningTierInput]**](DunningTierInput.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.dunning_policy_update import DunningPolicyUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of DunningPolicyUpdate from a JSON string
dunning_policy_update_instance = DunningPolicyUpdate.from_json(json)
# print the JSON string representation of the object
print(DunningPolicyUpdate.to_json())

# convert the object into a dict
dunning_policy_update_dict = dunning_policy_update_instance.to_dict()
# create an instance of DunningPolicyUpdate from a dict
dunning_policy_update_from_dict = DunningPolicyUpdate.from_dict(dunning_policy_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


