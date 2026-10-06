# BalanceFreezePublic

Full schema for returning balance freeze information to admins.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**balance_id** | **str** |  | 
**amount** | **str** |  | 
**reason** | **str** |  | 
**status** | [**FreezeStatus**](FreezeStatus.md) |  | 
**internal_reason** | **str** |  | 
**system_reason** | [**BalanceFreezeSystemReason**](BalanceFreezeSystemReason.md) |  | 
**created_by** | **str** |  | 
**resolved_by** | **str** |  | 
**created_at** | **datetime** |  | 
**resolved_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.balance_freeze_public import BalanceFreezePublic

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceFreezePublic from a JSON string
balance_freeze_public_instance = BalanceFreezePublic.from_json(json)
# print the JSON string representation of the object
print(BalanceFreezePublic.to_json())

# convert the object into a dict
balance_freeze_public_dict = balance_freeze_public_instance.to_dict()
# create an instance of BalanceFreezePublic from a dict
balance_freeze_public_from_dict = BalanceFreezePublic.from_dict(balance_freeze_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


