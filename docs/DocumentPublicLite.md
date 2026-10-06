# DocumentPublicLite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | [**DocumentType**](DocumentType.md) |  | 
**name** | **str** |  | 
**service_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.document_public_lite import DocumentPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentPublicLite from a JSON string
document_public_lite_instance = DocumentPublicLite.from_json(json)
# print the JSON string representation of the object
print(DocumentPublicLite.to_json())

# convert the object into a dict
document_public_lite_dict = document_public_lite_instance.to_dict()
# create an instance of DocumentPublicLite from a dict
document_public_lite_from_dict = DocumentPublicLite.from_dict(document_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


