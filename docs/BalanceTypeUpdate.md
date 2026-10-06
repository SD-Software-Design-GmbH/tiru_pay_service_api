# BalanceTypeUpdate

Schema for updating an existing balance type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**unit_singular_name** | **str** |  | [optional] 
**unit_plural_name** | **str** |  | [optional] 
**unit_allow_decimal** | **bool** |  | [optional] 
**payg_payment_grace_days** | **int** |  | [optional] 
**excluded_from_referral_spend** | **bool** |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**unit_singular_translations** | **Dict[str, str]** |  | [optional] 
**unit_plural_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_type_update import BalanceTypeUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceTypeUpdate from a JSON string
balance_type_update_instance = BalanceTypeUpdate.from_json(json)
# print the JSON string representation of the object
print(BalanceTypeUpdate.to_json())

# convert the object into a dict
balance_type_update_dict = balance_type_update_instance.to_dict()
# create an instance of BalanceTypeUpdate from a dict
balance_type_update_from_dict = BalanceTypeUpdate.from_dict(balance_type_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


