# BalanceCreate

Schema for creating a new balance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_id** | **str** |  | 
**balance_type_id** | **str** |  | 
**current_balance** | [**CurrentBalance**](CurrentBalance.md) |  | [optional] 
**payg** | **bool** |  | [optional] 
**default_timeout_reservation** | **int** | Default timeout in seconds for reservations. Can be overridden by balance usage objects. (1h&#x3D;3600s, 1d&#x3D;86400s) | [optional] [default to 172800]
**max_timeout_reservation** | **int** | Maximum timeout in seconds for reservations. (1h&#x3D;3600s, 1d&#x3D;86400s) | [optional] [default to 172800]

## Example

```python
from tiru_pay_service_api.models.balance_create import BalanceCreate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceCreate from a JSON string
balance_create_instance = BalanceCreate.from_json(json)
# print the JSON string representation of the object
print(BalanceCreate.to_json())

# convert the object into a dict
balance_create_dict = balance_create_instance.to_dict()
# create an instance of BalanceCreate from a dict
balance_create_from_dict = BalanceCreate.from_dict(balance_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


