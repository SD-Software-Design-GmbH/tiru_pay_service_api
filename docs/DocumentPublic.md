# DocumentPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | [**DocumentType**](DocumentType.md) |  | 
**name** | **str** |  | 
**service_id** | **str** |  | 
**internal_description** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.document_public import DocumentPublic

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentPublic from a JSON string
document_public_instance = DocumentPublic.from_json(json)
# print the JSON string representation of the object
print(DocumentPublic.to_json())

# convert the object into a dict
document_public_dict = document_public_instance.to_dict()
# create an instance of DocumentPublic from a dict
document_public_from_dict = DocumentPublic.from_dict(document_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


