# BalancePublic

Schema for returning balance information to clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**customer_id** | **str** |  | 
**current_balance** | **str** |  | 
**payg** | **bool** |  | 
**mandate_id** | **str** |  | [optional] 
**balance_type** | [**BalanceTypePublicLite**](BalanceTypePublicLite.md) |  | [optional] 
**testmode** | **bool** |  | 
**balance_type_id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**payg_activations** | [**List[PaygActivationPublicLite]**](PaygActivationPublicLite.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_public import BalancePublic

# TODO update the JSON string below
json = "{}"
# create an instance of BalancePublic from a JSON string
balance_public_instance = BalancePublic.from_json(json)
# print the JSON string representation of the object
print(BalancePublic.to_json())

# convert the object into a dict
balance_public_dict = balance_public_instance.to_dict()
# create an instance of BalancePublic from a dict
balance_public_from_dict = BalancePublic.from_dict(balance_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


