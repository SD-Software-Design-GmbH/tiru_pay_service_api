# ExerciseTerminationRightRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**price_change_group_id** | **str** |  | 
**subscription_ids** | **List[str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.exercise_termination_right_request import ExerciseTerminationRightRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ExerciseTerminationRightRequest from a JSON string
exercise_termination_right_request_instance = ExerciseTerminationRightRequest.from_json(json)
# print the JSON string representation of the object
print(ExerciseTerminationRightRequest.to_json())

# convert the object into a dict
exercise_termination_right_request_dict = exercise_termination_right_request_instance.to_dict()
# create an instance of ExerciseTerminationRightRequest from a dict
exercise_termination_right_request_from_dict = ExerciseTerminationRightRequest.from_dict(exercise_termination_right_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


