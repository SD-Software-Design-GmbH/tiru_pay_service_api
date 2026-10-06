# TaxHistoryEntry

A single processed tax log entry in the payment history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**order_position_id** | **str** |  | 
**country_code** | **str** |  | 
**country_name** | **str** |  | 
**tax_category_id** | **str** |  | 
**tax_rate** | **float** |  | 
**tax_value** | **str** |  | 
**status** | [**TaxStatus**](TaxStatus.md) |  | 
**invoice_date** | **datetime** |  | 
**refund_date** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.tax_history_entry import TaxHistoryEntry

# TODO update the JSON string below
json = "{}"
# create an instance of TaxHistoryEntry from a JSON string
tax_history_entry_instance = TaxHistoryEntry.from_json(json)
# print the JSON string representation of the object
print(TaxHistoryEntry.to_json())

# convert the object into a dict
tax_history_entry_dict = tax_history_entry_instance.to_dict()
# create an instance of TaxHistoryEntry from a dict
tax_history_entry_from_dict = TaxHistoryEntry.from_dict(tax_history_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


