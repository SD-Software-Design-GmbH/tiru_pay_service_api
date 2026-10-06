# TaxCategoryPublicExtended

Full schema for returning a tax category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**tax** | **float** |  | 
**description** | **str** |  | 
**country_code** | **str** |  | 
**name_translations** | **Dict[str, str]** |  | 
**description_translations** | **Dict[str, str]** |  | 

## Example

```python
from tiru_pay_service_api.models.tax_category_public_extended import TaxCategoryPublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of TaxCategoryPublicExtended from a JSON string
tax_category_public_extended_instance = TaxCategoryPublicExtended.from_json(json)
# print the JSON string representation of the object
print(TaxCategoryPublicExtended.to_json())

# convert the object into a dict
tax_category_public_extended_dict = tax_category_public_extended_instance.to_dict()
# create an instance of TaxCategoryPublicExtended from a dict
tax_category_public_extended_from_dict = TaxCategoryPublicExtended.from_dict(tax_category_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


