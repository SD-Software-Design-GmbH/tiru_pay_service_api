# InvoiceSequenceUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next_sequence** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.invoice_sequence_update import InvoiceSequenceUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceSequenceUpdate from a JSON string
invoice_sequence_update_instance = InvoiceSequenceUpdate.from_json(json)
# print the JSON string representation of the object
print(InvoiceSequenceUpdate.to_json())

# convert the object into a dict
invoice_sequence_update_dict = invoice_sequence_update_instance.to_dict()
# create an instance of InvoiceSequenceUpdate from a dict
invoice_sequence_update_from_dict = InvoiceSequenceUpdate.from_dict(invoice_sequence_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


