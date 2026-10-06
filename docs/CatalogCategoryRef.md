# CatalogCategoryRef

Category of a catalog item.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.catalog_category_ref import CatalogCategoryRef

# TODO update the JSON string below
json = "{}"
# create an instance of CatalogCategoryRef from a JSON string
catalog_category_ref_instance = CatalogCategoryRef.from_json(json)
# print the JSON string representation of the object
print(CatalogCategoryRef.to_json())

# convert the object into a dict
catalog_category_ref_dict = catalog_category_ref_instance.to_dict()
# create an instance of CatalogCategoryRef from a dict
catalog_category_ref_from_dict = CatalogCategoryRef.from_dict(catalog_category_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


