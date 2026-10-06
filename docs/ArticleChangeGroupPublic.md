# ArticleChangeGroupPublic

Public representation of an article change group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**effective_date** | **datetime** |  | [optional] 
**effective_date_new_customers** | **datetime** |  | 
**policy** | [**ArticleChangePolicy**](ArticleChangePolicy.md) |  | 
**status** | [**ArticleChangeGroupStatus**](ArticleChangeGroupStatus.md) |  | 
**service_id** | **str** |  | 
**created_at** | **datetime** |  | 
**changes** | [**List[ScheduledArticleChangePublic]**](ScheduledArticleChangePublic.md) |  | [optional] 
**consents** | [**List[ArticleChangeConsentPublicLite]**](ArticleChangeConsentPublicLite.md) |  | [optional] 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_change_group_public import ArticleChangeGroupPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleChangeGroupPublic from a JSON string
article_change_group_public_instance = ArticleChangeGroupPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleChangeGroupPublic.to_json())

# convert the object into a dict
article_change_group_public_dict = article_change_group_public_instance.to_dict()
# create an instance of ArticleChangeGroupPublic from a dict
article_change_group_public_from_dict = ArticleChangeGroupPublic.from_dict(article_change_group_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


