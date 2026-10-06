# InvoiceStatusResult

Result of checking invoice status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_invoice_id** | **str** |  | 
**status** | [**InvoiceStatus**](InvoiceStatus.md) |  | 
**paid_amount** | **str** |  | [optional] 
**outstanding_amount** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.invoice_status_result import InvoiceStatusResult

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceStatusResult from a JSON string
invoice_status_result_instance = InvoiceStatusResult.from_json(json)
# print the JSON string representation of the object
print(InvoiceStatusResult.to_json())

# convert the object into a dict
invoice_status_result_dict = invoice_status_result_instance.to_dict()
# create an instance of InvoiceStatusResult from a dict
invoice_status_result_from_dict = InvoiceStatusResult.from_dict(invoice_status_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


