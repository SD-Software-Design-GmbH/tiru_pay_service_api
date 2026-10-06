# ExerciseTerminationRightResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consent** | [**PriceChangeConsentPublic**](PriceChangeConsentPublic.md) |  | 
**subscriptions** | [**List[SubscriptionPublic]**](SubscriptionPublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.exercise_termination_right_response import ExerciseTerminationRightResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ExerciseTerminationRightResponse from a JSON string
exercise_termination_right_response_instance = ExerciseTerminationRightResponse.from_json(json)
# print the JSON string representation of the object
print(ExerciseTerminationRightResponse.to_json())

# convert the object into a dict
exercise_termination_right_response_dict = exercise_termination_right_response_instance.to_dict()
# create an instance of ExerciseTerminationRightResponse from a dict
exercise_termination_right_response_from_dict = ExerciseTerminationRightResponse.from_dict(exercise_termination_right_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


