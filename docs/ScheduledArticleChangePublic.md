# ScheduledArticleChangePublic

Public representation of a scheduled article change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**change_kind** | [**ArticleChangeKind**](ArticleChangeKind.md) |  | 
**old_feature_links** | [**List[ArticleFeatureChangeItem]**](ArticleFeatureChangeItem.md) |  | [optional] 
**new_feature_links** | [**List[ArticleFeatureChangeItem]**](ArticleFeatureChangeItem.md) |  | [optional] 
**old_payg_plan_id** | **str** |  | [optional] 
**new_payg_plan_id** | **str** |  | [optional] 
**balance_type_id** | **str** |  | [optional] 
**old_topup_amount** | **str** |  | [optional] 
**new_topup_amount** | **str** |  | [optional] 
**article_document_id** | **str** |  | [optional] 
**link_direction** | [**ArticleDocumentLinkDirection**](ArticleDocumentLinkDirection.md) |  | [optional] 
**article** | [**ArticlePublicLite**](ArticlePublicLite.md) |  | [optional] 
**article_extension** | [**ArticleExtensionPublicLite**](ArticleExtensionPublicLite.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.scheduled_article_change_public import ScheduledArticleChangePublic

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledArticleChangePublic from a JSON string
scheduled_article_change_public_instance = ScheduledArticleChangePublic.from_json(json)
# print the JSON string representation of the object
print(ScheduledArticleChangePublic.to_json())

# convert the object into a dict
scheduled_article_change_public_dict = scheduled_article_change_public_instance.to_dict()
# create an instance of ScheduledArticleChangePublic from a dict
scheduled_article_change_public_from_dict = ScheduledArticleChangePublic.from_dict(scheduled_article_change_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


