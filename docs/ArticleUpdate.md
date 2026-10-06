# ArticleUpdate

The ArticleUpdate schema which is used to update an existing article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**hidden** | **bool** |  | [optional] 
**article_category_id** | **str** |  | [optional] 
**allow_multiple** | **bool** |  | [optional] 
**interval** | [**Interval**](Interval.md) |  | [optional] 
**min_term_periods** | **int** |  | [optional] 
**features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) |  | [optional] 
**balance_topups** | [**List[ArticleBalanceTopupCreate]**](ArticleBalanceTopupCreate.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_update import ArticleUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleUpdate from a JSON string
article_update_instance = ArticleUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleUpdate.to_json())

# convert the object into a dict
article_update_dict = article_update_instance.to_dict()
# create an instance of ArticleUpdate from a dict
article_update_from_dict = ArticleUpdate.from_dict(article_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


