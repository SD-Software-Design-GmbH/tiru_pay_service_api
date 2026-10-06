# FilePublic

Public schema for files, with more data available

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**filename** | **str** |  | 
**content_type** | **str** |  | 
**size** | **int** |  | 
**category** | [**FileCategory**](FileCategory.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**deleted_at** | **datetime** |  | 
**blur_hash** | **str** |  | 
**checksum_sha256** | **str** |  | 
**width** | **int** |  | 
**height** | **int** |  | 
**focus_x** | **float** |  | 
**focus_y** | **float** |  | 
**variants** | [**List[FileVariantPublic]**](FileVariantPublic.md) |  | [optional] [default to []]
**s3_key** | **str** |  | 
**bucket** | **str** |  | 
**uploaded_by** | **str** |  | 
**organization_id** | **str** |  | 
**service_id** | **str** |  | 
**s3_configuration_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.file_public import FilePublic

# TODO update the JSON string below
json = "{}"
# create an instance of FilePublic from a JSON string
file_public_instance = FilePublic.from_json(json)
# print the JSON string representation of the object
print(FilePublic.to_json())

# convert the object into a dict
file_public_dict = file_public_instance.to_dict()
# create an instance of FilePublic from a dict
file_public_from_dict = FilePublic.from_dict(file_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


