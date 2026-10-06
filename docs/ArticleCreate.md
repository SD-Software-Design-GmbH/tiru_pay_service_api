# ArticleCreate

The ArticleCreate schema which is used to create a new article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**hidden** | **bool** |  | [optional] [default to False]
**is_subscription** | **bool** |  | [optional] [default to False]
**allow_multiple** | **bool** |  | [optional] [default to False]
**article_category_id** | **str** |  | 
**interval** | [**Interval**](Interval.md) |  | [optional] 
**min_term_periods** | **int** |  | [optional] 
**features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) |  | [optional] 
**balance_topups** | [**List[ArticleBalanceTopupCreate]**](ArticleBalanceTopupCreate.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_create import ArticleCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCreate from a JSON string
article_create_instance = ArticleCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleCreate.to_json())

# convert the object into a dict
article_create_dict = article_create_instance.to_dict()
# create an instance of ArticleCreate from a dict
article_create_from_dict = ArticleCreate.from_dict(article_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


