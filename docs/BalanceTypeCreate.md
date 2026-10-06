# BalanceTypeCreate

Schema for creating a new balance type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**unit_singular_name** | **str** |  | [optional] [default to 'unit']
**unit_plural_name** | **str** |  | [optional] [default to 'units']
**unit_allow_decimal** | **bool** |  | [optional] [default to True]
**description** | **str** |  | [optional] 
**payment_mode** | [**BalancePaymentMode**](BalancePaymentMode.md) |  | [optional] 
**service_id** | **str** |  | 
**payg_payment_grace_days** | **int** |  | [optional] 
**excluded_from_referral_spend** | **bool** |  | [optional] [default to True]
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**unit_singular_translations** | **Dict[str, str]** |  | [optional] 
**unit_plural_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_type_create import BalanceTypeCreate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceTypeCreate from a JSON string
balance_type_create_instance = BalanceTypeCreate.from_json(json)
# print the JSON string representation of the object
print(BalanceTypeCreate.to_json())

# convert the object into a dict
balance_type_create_dict = balance_type_create_instance.to_dict()
# create an instance of BalanceTypeCreate from a dict
balance_type_create_from_dict = BalanceTypeCreate.from_dict(balance_type_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


