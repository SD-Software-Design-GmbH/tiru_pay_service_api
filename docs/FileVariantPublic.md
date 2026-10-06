# FileVariantPublic

Public schema for a file variant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**format** | [**FileVariantFormat**](FileVariantFormat.md) |  | 
**aspect_ratio** | [**FileVariantAspectRatio**](FileVariantAspectRatio.md) |  | 
**width** | **int** |  | 
**height** | **int** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.file_variant_public import FileVariantPublic

# TODO update the JSON string below
json = "{}"
# create an instance of FileVariantPublic from a JSON string
file_variant_public_instance = FileVariantPublic.from_json(json)
# print the JSON string representation of the object
print(FileVariantPublic.to_json())

# convert the object into a dict
file_variant_public_dict = file_variant_public_instance.to_dict()
# create an instance of FileVariantPublic from a dict
file_variant_public_from_dict = FileVariantPublic.from_dict(file_variant_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


