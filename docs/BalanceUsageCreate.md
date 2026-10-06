# BalanceUsageCreate

Schema for creating a new balance usage record.  Provide items (list of BalanceUsageItemCreate) for both prepaid and PAYG balances. For PAYG, prices are resolved internally from the active PaygActivation category prices.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**balance_id** | **str** |  | 
**items** | [**List[BalanceUsageItemCreate]**](BalanceUsageItemCreate.md) |  | [optional] [default to []]

## Example

```python
from tiru_pay_service_api.models.balance_usage_create import BalanceUsageCreate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageCreate from a JSON string
balance_usage_create_instance = BalanceUsageCreate.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageCreate.to_json())

# convert the object into a dict
balance_usage_create_dict = balance_usage_create_instance.to_dict()
# create an instance of BalanceUsageCreate from a dict
balance_usage_create_from_dict = BalanceUsageCreate.from_dict(balance_usage_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


