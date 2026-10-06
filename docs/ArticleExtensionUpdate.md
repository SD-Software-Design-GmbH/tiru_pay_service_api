# ArticleExtensionUpdate

The ArticleExtensionUpdate schema which is used to update an existing article extension.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**hidden** | **bool** |  | [optional] 
**allow_multiple** | **bool** |  | [optional] 
**features** | [**List[ArticleExtensionCreateFeaturesInner]**](ArticleExtensionCreateFeaturesInner.md) |  | [optional] 
**balance_topups** | [**List[ArticleBalanceTopupCreate]**](ArticleBalanceTopupCreate.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_extension_update import ArticleExtensionUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleExtensionUpdate from a JSON string
article_extension_update_instance = ArticleExtensionUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleExtensionUpdate.to_json())

# convert the object into a dict
article_extension_update_dict = article_extension_update_instance.to_dict()
# create an instance of ArticleExtensionUpdate from a dict
article_extension_update_from_dict = ArticleExtensionUpdate.from_dict(article_extension_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


