# BalanceUpdate

Schema for updating an existing balance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_balance** | [**CurrentBalance1**](CurrentBalance1.md) |  | [optional] 
**default_timeout_reservation** | **int** | Default timeout in seconds for reservations. Can be overridden by balance usage objects. (1h&#x3D;3600s, 1d&#x3D;86400s) | [optional] 
**max_timeout_reservation** | **int** | Maximum timeout in seconds for reservations. (1h&#x3D;3600s, 1d&#x3D;86400s) | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_update import BalanceUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUpdate from a JSON string
balance_update_instance = BalanceUpdate.from_json(json)
# print the JSON string representation of the object
print(BalanceUpdate.to_json())

# convert the object into a dict
balance_update_dict = balance_update_instance.to_dict()
# create an instance of BalanceUpdate from a dict
balance_update_from_dict = BalanceUpdate.from_dict(balance_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


