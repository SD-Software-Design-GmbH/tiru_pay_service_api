# ArticleExtensionCreate

The ArticleExtensionCreate schema which is used to create a new article extension.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**allow_multiple** | **bool** |  | [optional] [default to False]
**hidden** | **bool** |  | [optional] [default to False]
**article_id** | **str** |  | 
**features** | [**List[ArticleExtensionCreateFeaturesInner]**](ArticleExtensionCreateFeaturesInner.md) |  | [optional] 
**balance_topups** | [**List[ArticleBalanceTopupCreate]**](ArticleBalanceTopupCreate.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_extension_create import ArticleExtensionCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleExtensionCreate from a JSON string
article_extension_create_instance = ArticleExtensionCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleExtensionCreate.to_json())

# convert the object into a dict
article_extension_create_dict = article_extension_create_instance.to_dict()
# create an instance of ArticleExtensionCreate from a dict
article_extension_create_from_dict = ArticleExtensionCreate.from_dict(article_extension_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


