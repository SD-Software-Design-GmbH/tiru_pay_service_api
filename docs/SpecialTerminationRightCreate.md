# SpecialTerminationRightCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** |  | [optional] 
**valid_from** | **datetime** |  | 
**valid_until** | **datetime** |  | 
**cancellation_effective_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.special_termination_right_create import SpecialTerminationRightCreate

# TODO update the JSON string below
json = "{}"
# create an instance of SpecialTerminationRightCreate from a JSON string
special_termination_right_create_instance = SpecialTerminationRightCreate.from_json(json)
# print the JSON string representation of the object
print(SpecialTerminationRightCreate.to_json())

# convert the object into a dict
special_termination_right_create_dict = special_termination_right_create_instance.to_dict()
# create an instance of SpecialTerminationRightCreate from a dict
special_termination_right_create_from_dict = SpecialTerminationRightCreate.from_dict(special_termination_right_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


