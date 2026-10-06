# TaxCategoryPublic

Lite schema for returning a tax category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**tax** | **float** |  | 
**description** | **str** |  | 
**country_code** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.tax_category_public import TaxCategoryPublic

# TODO update the JSON string below
json = "{}"
# create an instance of TaxCategoryPublic from a JSON string
tax_category_public_instance = TaxCategoryPublic.from_json(json)
# print the JSON string representation of the object
print(TaxCategoryPublic.to_json())

# convert the object into a dict
tax_category_public_dict = tax_category_public_instance.to_dict()
# create an instance of TaxCategoryPublic from a dict
tax_category_public_from_dict = TaxCategoryPublic.from_dict(tax_category_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


