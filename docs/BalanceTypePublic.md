# BalanceTypePublic

Schema for returning balance type information to clients.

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
**payment_mode** | [**BalancePaymentMode**](BalancePaymentMode.md) |  | 
**payg_payment_grace_days** | **int** |  | [optional] 
**excluded_from_referral_spend** | **bool** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**unit_singular_translations** | **Dict[str, str]** |  | [optional] 
**unit_plural_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_type_public import BalanceTypePublic

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceTypePublic from a JSON string
balance_type_public_instance = BalanceTypePublic.from_json(json)
# print the JSON string representation of the object
print(BalanceTypePublic.to_json())

# convert the object into a dict
balance_type_public_dict = balance_type_public_instance.to_dict()
# create an instance of BalanceTypePublic from a dict
balance_type_public_from_dict = BalanceTypePublic.from_dict(balance_type_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


