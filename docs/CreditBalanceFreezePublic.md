# CreditBalanceFreezePublic

Full schema for returning credit balance freeze information to admins.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**credit_balance_id** | **str** |  | 
**amount** | **str** |  | 
**reason** | **str** |  | 
**status** | [**FreezeStatus**](FreezeStatus.md) |  | 
**internal_reason** | **str** |  | 
**created_by** | **str** |  | 
**resolved_by** | **str** |  | 
**created_at** | **datetime** |  | 
**resolved_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.credit_balance_freeze_public import CreditBalanceFreezePublic

# TODO update the JSON string below
json = "{}"
# create an instance of CreditBalanceFreezePublic from a JSON string
credit_balance_freeze_public_instance = CreditBalanceFreezePublic.from_json(json)
# print the JSON string representation of the object
print(CreditBalanceFreezePublic.to_json())

# convert the object into a dict
credit_balance_freeze_public_dict = credit_balance_freeze_public_instance.to_dict()
# create an instance of CreditBalanceFreezePublic from a dict
credit_balance_freeze_public_from_dict = CreditBalanceFreezePublic.from_dict(credit_balance_freeze_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


