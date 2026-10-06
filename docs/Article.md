# Article

An article is a product or service that can be sold to customers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted_at** | **datetime** |  | [optional] 
**deleted_by** | **str** |  | [optional] 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**net_price** | **str** | The net price of the article. Mutually exclusive with gross_price. | [optional] 
**gross_price** | **str** | The gross (tax-included) price of the article. Mutually exclusive with net_price. | [optional] 
**hidden** | **bool** |  | [optional] [default to False]
**is_subscription** | **bool** |  | [optional] [default to False]
**allow_multiple** | **bool** |  | [optional] [default to False]
**interval** | [**Interval**](Interval.md) |  | [optional] 
**min_term_periods** | **int** | Minimum term in number of billing intervals. Only relevant for subscription articles. | [optional] 
**article_category_id** | **str** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**id** | **str** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**import_external_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article import Article

# TODO update the JSON string below
json = "{}"
# create an instance of Article from a JSON string
article_instance = Article.from_json(json)
# print the JSON string representation of the object
print(Article.to_json())

# convert the object into a dict
article_dict = article_instance.to_dict()
# create an instance of Article from a dict
article_from_dict = Article.from_dict(article_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


