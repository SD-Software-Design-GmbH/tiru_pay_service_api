# DocumentVersionPublicLiteExtended

Extended version of DocumentVersionPublicLite with the Document

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**document_id** | **str** |  | 
**file_id** | **str** |  | 
**version** | **str** |  | 
**change_summary** | **str** |  | 
**required** | **bool** |  | 
**reaccept_on_purchase** | **bool** |  | 
**enforcement_mode** | [**DocumentEnforcementMode**](DocumentEnforcementMode.md) |  | 
**locale** | **str** |  | 
**checkout_consent_text** | **str** |  | 
**notification_date** | **datetime** |  | 
**publishing_date** | **datetime** |  | 
**published_at** | **datetime** |  | 
**document** | [**DocumentPublicLite**](DocumentPublicLite.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.document_version_public_lite_extended import DocumentVersionPublicLiteExtended

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentVersionPublicLiteExtended from a JSON string
document_version_public_lite_extended_instance = DocumentVersionPublicLiteExtended.from_json(json)
# print the JSON string representation of the object
print(DocumentVersionPublicLiteExtended.to_json())

# convert the object into a dict
document_version_public_lite_extended_dict = document_version_public_lite_extended_instance.to_dict()
# create an instance of DocumentVersionPublicLiteExtended from a dict
document_version_public_lite_extended_from_dict = DocumentVersionPublicLiteExtended.from_dict(document_version_public_lite_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


