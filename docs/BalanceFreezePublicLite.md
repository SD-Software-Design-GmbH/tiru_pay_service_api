# BalanceFreezePublicLite

Lite schema for returning balance freeze information to clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**balance_id** | **str** |  | 
**amount** | **str** |  | 
**reason** | **str** |  | 
**status** | [**FreezeStatus**](FreezeStatus.md) |  | 

## Example

```python
from tiru_pay_service_api.models.balance_freeze_public_lite import BalanceFreezePublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceFreezePublicLite from a JSON string
balance_freeze_public_lite_instance = BalanceFreezePublicLite.from_json(json)
# print the JSON string representation of the object
print(BalanceFreezePublicLite.to_json())

# convert the object into a dict
balance_freeze_public_lite_dict = balance_freeze_public_lite_instance.to_dict()
# create an instance of BalanceFreezePublicLite from a dict
balance_freeze_public_lite_from_dict = BalanceFreezePublicLite.from_dict(balance_freeze_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


