# ArticleChangeGroupUpdate

Schema for updating a draft article change group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**effective_date** | **datetime** |  | [optional] 
**effective_date_new_customers** | **datetime** |  | [optional] 
**policy** | [**ArticleChangePolicy**](ArticleChangePolicy.md) |  | [optional] 
**changes** | [**List[ScheduledArticleChangeInput]**](ScheduledArticleChangeInput.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_change_group_update import ArticleChangeGroupUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleChangeGroupUpdate from a JSON string
article_change_group_update_instance = ArticleChangeGroupUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleChangeGroupUpdate.to_json())

# convert the object into a dict
article_change_group_update_dict = article_change_group_update_instance.to_dict()
# create an instance of ArticleChangeGroupUpdate from a dict
article_change_group_update_from_dict = ArticleChangeGroupUpdate.from_dict(article_change_group_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


