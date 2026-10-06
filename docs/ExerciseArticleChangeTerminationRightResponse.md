# ExerciseArticleChangeTerminationRightResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consent** | [**ArticleChangeConsentPublic**](ArticleChangeConsentPublic.md) |  | 
**subscriptions** | [**List[SubscriptionPublic]**](SubscriptionPublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.exercise_article_change_termination_right_response import ExerciseArticleChangeTerminationRightResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ExerciseArticleChangeTerminationRightResponse from a JSON string
exercise_article_change_termination_right_response_instance = ExerciseArticleChangeTerminationRightResponse.from_json(json)
# print the JSON string representation of the object
print(ExerciseArticleChangeTerminationRightResponse.to_json())

# convert the object into a dict
exercise_article_change_termination_right_response_dict = exercise_article_change_termination_right_response_instance.to_dict()
# create an instance of ExerciseArticleChangeTerminationRightResponse from a dict
exercise_article_change_termination_right_response_from_dict = ExerciseArticleChangeTerminationRightResponse.from_dict(exercise_article_change_termination_right_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


