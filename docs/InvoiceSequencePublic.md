# InvoiceSequencePublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**service_id** | **str** |  | 
**document_type** | [**InvoiceDocumentType**](InvoiceDocumentType.md) |  | 
**next_sequence** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.invoice_sequence_public import InvoiceSequencePublic

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSequencePublic from a JSON string
invoice_sequence_public_instance = InvoiceSequencePublic.from_json(json)
# print the JSON string representation of the object
print(InvoiceSequencePublic.to_json())

# convert the object into a dict
invoice_sequence_public_dict = invoice_sequence_public_instance.to_dict()
# create an instance of InvoiceSequencePublic from a dict
invoice_sequence_public_from_dict = InvoiceSequencePublic.from_dict(invoice_sequence_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


