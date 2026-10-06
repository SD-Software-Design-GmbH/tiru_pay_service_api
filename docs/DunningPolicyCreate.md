# DunningPolicyCreate

Schema for creating a service's dunning policy, including its initial tier ladder.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_active** | **bool** |  | [optional] [default to False]
**tiers** | [**List[DunningTierInput]**](DunningTierInput.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.dunning_policy_create import DunningPolicyCreate

# TODO update the JSON string below
json = "{}"
# create an instance of DunningPolicyCreate from a JSON string
dunning_policy_create_instance = DunningPolicyCreate.from_json(json)
# print the JSON string representation of the object
print(DunningPolicyCreate.to_json())

# convert the object into a dict
dunning_policy_create_dict = dunning_policy_create_instance.to_dict()
# create an instance of DunningPolicyCreate from a dict
dunning_policy_create_from_dict = DunningPolicyCreate.from_dict(dunning_policy_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


