# BalanceTypePublicLite

Lite schema for returning balance type information to clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**service_id** | **str** |  | 
**unit_singular_name** | **str** |  | 
**unit_plural_name** | **str** |  | 
**unit_allow_decimal** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.balance_type_public_lite import BalanceTypePublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceTypePublicLite from a JSON string
balance_type_public_lite_instance = BalanceTypePublicLite.from_json(json)
# print the JSON string representation of the object
print(BalanceTypePublicLite.to_json())

# convert the object into a dict
balance_type_public_lite_dict = balance_type_public_lite_instance.to_dict()
# create an instance of BalanceTypePublicLite from a dict
balance_type_public_lite_from_dict = BalanceTypePublicLite.from_dict(balance_type_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


