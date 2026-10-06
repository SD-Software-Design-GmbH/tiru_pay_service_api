# ScheduledArticleChangeInput

Input for a single article change within a group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**change_kind** | [**ArticleChangeKind**](ArticleChangeKind.md) |  | 
**new_feature_links** | [**List[ArticleFeatureChangeItem]**](ArticleFeatureChangeItem.md) |  | [optional] 
**new_payg_plan_id** | **str** |  | [optional] 
**balance_type_id** | **str** |  | [optional] 
**new_topup_amount** | [**NewTopupAmount**](NewTopupAmount.md) |  | [optional] 
**article_document_id** | **str** |  | [optional] 
**link_direction** | [**ArticleDocumentLinkDirection**](ArticleDocumentLinkDirection.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.scheduled_article_change_input import ScheduledArticleChangeInput

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledArticleChangeInput from a JSON string
scheduled_article_change_input_instance = ScheduledArticleChangeInput.from_json(json)
# print the JSON string representation of the object
print(ScheduledArticleChangeInput.to_json())

# convert the object into a dict
scheduled_article_change_input_dict = scheduled_article_change_input_instance.to_dict()
# create an instance of ScheduledArticleChangeInput from a dict
scheduled_article_change_input_from_dict = ScheduledArticleChangeInput.from_dict(scheduled_article_change_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


