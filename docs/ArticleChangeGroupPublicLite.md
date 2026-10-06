# ArticleChangeGroupPublicLite

Lightweight representation of an article change group.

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

## Example

```python
from tiru_pay_service_api.models.article_change_group_public_lite import ArticleChangeGroupPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleChangeGroupPublicLite from a JSON string
article_change_group_public_lite_instance = ArticleChangeGroupPublicLite.from_json(json)
# print the JSON string representation of the object
print(ArticleChangeGroupPublicLite.to_json())

# convert the object into a dict
article_change_group_public_lite_dict = article_change_group_public_lite_instance.to_dict()
# create an instance of ArticleChangeGroupPublicLite from a dict
article_change_group_public_lite_from_dict = ArticleChangeGroupPublicLite.from_dict(article_change_group_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


