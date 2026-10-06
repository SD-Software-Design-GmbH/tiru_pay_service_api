# PaginatedResultDocumentVersionPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[DocumentVersionPublic]**](DocumentVersionPublic.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_document_version_public import PaginatedResultDocumentVersionPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultDocumentVersionPublic from a JSON string
paginated_result_document_version_public_instance = PaginatedResultDocumentVersionPublic.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultDocumentVersionPublic.to_json())

# convert the object into a dict
paginated_result_document_version_public_dict = paginated_result_document_version_public_instance.to_dict()
# create an instance of PaginatedResultDocumentVersionPublic from a dict
paginated_result_document_version_public_from_dict = PaginatedResultDocumentVersionPublic.from_dict(paginated_result_document_version_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


