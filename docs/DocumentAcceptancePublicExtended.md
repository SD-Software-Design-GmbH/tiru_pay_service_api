# DocumentAcceptancePublicExtended

Extended version of DocumentAcceptancePublic with related DocumentVersion information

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
**document_version** | [**DocumentVersionPublicLiteExtended**](DocumentVersionPublicLiteExtended.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.document_acceptance_public_extended import DocumentAcceptancePublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentAcceptancePublicExtended from a JSON string
document_acceptance_public_extended_instance = DocumentAcceptancePublicExtended.from_json(json)
# print the JSON string representation of the object
print(DocumentAcceptancePublicExtended.to_json())

# convert the object into a dict
document_acceptance_public_extended_dict = document_acceptance_public_extended_instance.to_dict()
# create an instance of DocumentAcceptancePublicExtended from a dict
document_acceptance_public_extended_from_dict = DocumentAcceptancePublicExtended.from_dict(document_acceptance_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


