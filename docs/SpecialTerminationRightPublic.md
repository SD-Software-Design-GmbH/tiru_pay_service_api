# SpecialTerminationRightPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**price_change_group_id** | **str** |  | [optional] 
**article_change_group_id** | **str** |  | [optional] 
**country_code** | **str** |  | [optional] 
**valid_from** | **datetime** |  | 
**valid_until** | **datetime** |  | 
**cancellation_effective_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.special_termination_right_public import SpecialTerminationRightPublic

# TODO update the JSON string below
json = "{}"
# create an instance of SpecialTerminationRightPublic from a JSON string
special_termination_right_public_instance = SpecialTerminationRightPublic.from_json(json)
# print the JSON string representation of the object
print(SpecialTerminationRightPublic.to_json())

# convert the object into a dict
special_termination_right_public_dict = special_termination_right_public_instance.to_dict()
# create an instance of SpecialTerminationRightPublic from a dict
special_termination_right_public_from_dict = SpecialTerminationRightPublic.from_dict(special_termination_right_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


