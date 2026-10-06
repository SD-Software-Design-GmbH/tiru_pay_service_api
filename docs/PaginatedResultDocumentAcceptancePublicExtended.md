# PaginatedResultDocumentAcceptancePublicExtended


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[DocumentAcceptancePublicExtended]**](DocumentAcceptancePublicExtended.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_document_acceptance_public_extended import PaginatedResultDocumentAcceptancePublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultDocumentAcceptancePublicExtended from a JSON string
paginated_result_document_acceptance_public_extended_instance = PaginatedResultDocumentAcceptancePublicExtended.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultDocumentAcceptancePublicExtended.to_json())

# convert the object into a dict
paginated_result_document_acceptance_public_extended_dict = paginated_result_document_acceptance_public_extended_instance.to_dict()
# create an instance of PaginatedResultDocumentAcceptancePublicExtended from a dict
paginated_result_document_acceptance_public_extended_from_dict = PaginatedResultDocumentAcceptancePublicExtended.from_dict(paginated_result_document_acceptance_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


