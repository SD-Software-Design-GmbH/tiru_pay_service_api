# TaxHistoryResponse

Response schema for GET /tax/history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**by_country** | [**List[TaxHistoryByCountry]**](TaxHistoryByCountry.md) |  | 

## Example

```python
from tiru_pay_service_api.models.tax_history_response import TaxHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TaxHistoryResponse from a JSON string
tax_history_response_instance = TaxHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(TaxHistoryResponse.to_json())

# convert the object into a dict
tax_history_response_dict = tax_history_response_instance.to_dict()
# create an instance of TaxHistoryResponse from a dict
tax_history_response_from_dict = TaxHistoryResponse.from_dict(tax_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


