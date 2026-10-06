# TaxHistoryByCountry

Aggregated tax history for a specific country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** |  | 
**country_name** | **str** |  | 
**total_paid** | **str** | Sum of tax_value for PAID entries | 
**total_offset** | **str** | Sum of tax_value for real-credit offset entries only (REFUND_PARTIAL_OFFSET, REFUND_AFTER_PAYMENT_OFFSET, REFUND_PARTIAL_AFTER_PAYMENT_OFFSET, WITHDRAWAL_AFTER_PAYMENT_OFFSET, REVOKED_AFTER_PAYMENT_OFFSET) - excludes zero-effect closures (REFUND_OFFSET, WITHDRAWAL_OFFSET, REVOKED_OFFSET), which still appear in &#x60;entries&#x60; but contribute nothing here since no tax was ever paid to the authority in the first place | 
**entries** | [**List[TaxHistoryEntry]**](TaxHistoryEntry.md) |  | 

## Example

```python
from tiru_pay_service_api.models.tax_history_by_country import TaxHistoryByCountry

# TODO update the JSON string below
json = "{}"
# create an instance of TaxHistoryByCountry from a JSON string
tax_history_by_country_instance = TaxHistoryByCountry.from_json(json)
# print the JSON string representation of the object
print(TaxHistoryByCountry.to_json())

# convert the object into a dict
tax_history_by_country_dict = tax_history_by_country_instance.to_dict()
# create an instance of TaxHistoryByCountry from a dict
tax_history_by_country_from_dict = TaxHistoryByCountry.from_dict(tax_history_by_country_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


