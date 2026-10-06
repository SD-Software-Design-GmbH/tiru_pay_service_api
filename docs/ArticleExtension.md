# ArticleExtension

An article extension is an additional article that can be added to an existing article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted_at** | **datetime** |  | [optional] 
**deleted_by** | **str** |  | [optional] 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**net_price** | **str** | The net price of the article extension. Mutually exclusive with gross_price. | [optional] 
**gross_price** | **str** | The gross (tax-included) price of the article extension. Mutually exclusive with net_price. | [optional] 
**allow_multiple** | **bool** |  | [optional] [default to False]
**hidden** | **bool** |  | [optional] [default to False]
**created_at** | **datetime** |  | [optional] 
**article_id** | **str** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**id** | **str** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**import_external_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_extension import ArticleExtension

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleExtension from a JSON string
article_extension_instance = ArticleExtension.from_json(json)
# print the JSON string representation of the object
print(ArticleExtension.to_json())

# convert the object into a dict
article_extension_dict = article_extension_instance.to_dict()
# create an instance of ArticleExtension from a dict
article_extension_from_dict = ArticleExtension.from_dict(article_extension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


