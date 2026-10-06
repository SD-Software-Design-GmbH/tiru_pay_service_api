# CatalogItemPublic

One orderable item of the catalog: an article, or an extension together with its parent article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**CatalogItemKind**](CatalogItemKind.md) |  | 
**article** | [**ArticlePublicLite**](ArticlePublicLite.md) | The article itself, or the parent article of the extension | 
**extension** | [**ArticleExtensionPublicLite**](ArticleExtensionPublicLite.md) |  | [optional] 
**category** | [**CatalogCategoryRef**](CatalogCategoryRef.md) |  | 
**is_hidden** | **bool** |  | 
**is_available** | **bool** | Whether the item can be ordered in the requested country; empty without a country filter | [optional] 
**availability** | [**CatalogItemAvailability**](CatalogItemAvailability.md) | Price of the item in the requested country | [optional] 

## Example

```python
from tiru_pay_service_api.models.catalog_item_public import CatalogItemPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CatalogItemPublic from a JSON string
catalog_item_public_instance = CatalogItemPublic.from_json(json)
# print the JSON string representation of the object
print(CatalogItemPublic.to_json())

# convert the object into a dict
catalog_item_public_dict = catalog_item_public_instance.to_dict()
# create an instance of CatalogItemPublic from a dict
catalog_item_public_from_dict = CatalogItemPublic.from_dict(catalog_item_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


