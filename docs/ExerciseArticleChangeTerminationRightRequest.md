# ExerciseArticleChangeTerminationRightRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_change_group_id** | **str** |  | 
**subscription_ids** | **List[str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.exercise_article_change_termination_right_request import ExerciseArticleChangeTerminationRightRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ExerciseArticleChangeTerminationRightRequest from a JSON string
exercise_article_change_termination_right_request_instance = ExerciseArticleChangeTerminationRightRequest.from_json(json)
# print the JSON string representation of the object
print(ExerciseArticleChangeTerminationRightRequest.to_json())

# convert the object into a dict
exercise_article_change_termination_right_request_dict = exercise_article_change_termination_right_request_instance.to_dict()
# create an instance of ExerciseArticleChangeTerminationRightRequest from a dict
exercise_article_change_termination_right_request_from_dict = ExerciseArticleChangeTerminationRightRequest.from_dict(exercise_article_change_termination_right_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


