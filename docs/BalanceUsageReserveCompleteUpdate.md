# BalanceUsageReserveCompleteUpdate

Schema for completing a reserved balance usage record.  Provide items (list of BalanceUsageItemCreate) for both prepaid and PAYG balances.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[BalanceUsageItemCreate]**](BalanceUsageItemCreate.md) |  | [optional] [default to []]

## Example

```python
from tiru_pay_service_api.models.balance_usage_reserve_complete_update import BalanceUsageReserveCompleteUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageReserveCompleteUpdate from a JSON string
balance_usage_reserve_complete_update_instance = BalanceUsageReserveCompleteUpdate.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageReserveCompleteUpdate.to_json())

# convert the object into a dict
balance_usage_reserve_complete_update_dict = balance_usage_reserve_complete_update_instance.to_dict()
# create an instance of BalanceUsageReserveCompleteUpdate from a dict
balance_usage_reserve_complete_update_from_dict = BalanceUsageReserveCompleteUpdate.from_dict(balance_usage_reserve_complete_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


