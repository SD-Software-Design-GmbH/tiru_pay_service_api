# ArticleChangeGroupCreate

Schema for creating an article change group with its changes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**effective_date** | **datetime** |  | [optional] 
**effective_date_new_customers** | **datetime** |  | 
**policy** | [**ArticleChangePolicy**](ArticleChangePolicy.md) |  | 
**changes** | [**List[ScheduledArticleChangeInput]**](ScheduledArticleChangeInput.md) |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_change_group_create import ArticleChangeGroupCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleChangeGroupCreate from a JSON string
article_change_group_create_instance = ArticleChangeGroupCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleChangeGroupCreate.to_json())

# convert the object into a dict
article_change_group_create_dict = article_change_group_create_instance.to_dict()
# create an instance of ArticleChangeGroupCreate from a dict
article_change_group_create_from_dict = ArticleChangeGroupCreate.from_dict(article_change_group_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


