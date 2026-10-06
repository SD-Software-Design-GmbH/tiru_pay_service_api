# CurrencyConversionRequestPublic

Full schema for returning conversion request information to admins.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**customer_id** | **str** |  | 
**source_currency** | **str** |  | 
**target_currency** | **str** |  | 
**source_amount** | **str** |  | 
**suggested_rate** | **str** |  | 
**suggested_target_amount** | **str** |  | 
**final_rate** | **str** |  | 
**final_target_amount** | **str** |  | 
**status** | [**ConversionRequestStatus**](ConversionRequestStatus.md) |  | 
**created_at** | **datetime** |  | 
**service_id** | **str** |  | 
**requested_by** | **str** |  | 
**resolved_by** | **str** |  | 
**resolved_at** | **datetime** |  | 
**rejection_reason** | **str** |  | 
**source_transaction_id** | **str** |  | 
**target_transaction_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.currency_conversion_request_public import CurrencyConversionRequestPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CurrencyConversionRequestPublic from a JSON string
currency_conversion_request_public_instance = CurrencyConversionRequestPublic.from_json(json)
# print the JSON string representation of the object
print(CurrencyConversionRequestPublic.to_json())

# convert the object into a dict
currency_conversion_request_public_dict = currency_conversion_request_public_instance.to_dict()
# create an instance of CurrencyConversionRequestPublic from a dict
currency_conversion_request_public_from_dict = CurrencyConversionRequestPublic.from_dict(currency_conversion_request_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


