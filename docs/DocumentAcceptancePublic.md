# DocumentAcceptancePublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**customer_id** | **str** |  | 
**document_version_id** | **str** |  | 
**accepted_by_user_id** | **str** |  | 
**accepted_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.document_acceptance_public import DocumentAcceptancePublic

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentAcceptancePublic from a JSON string
document_acceptance_public_instance = DocumentAcceptancePublic.from_json(json)
# print the JSON string representation of the object
print(DocumentAcceptancePublic.to_json())

# convert the object into a dict
document_acceptance_public_dict = document_acceptance_public_instance.to_dict()
# create an instance of DocumentAcceptancePublic from a dict
document_acceptance_public_from_dict = DocumentAcceptancePublic.from_dict(document_acceptance_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


