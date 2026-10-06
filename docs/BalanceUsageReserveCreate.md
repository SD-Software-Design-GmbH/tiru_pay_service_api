# BalanceUsageReserveCreate

Schema for reserving a new balance usage record.  Provide items (list of BalanceUsageItemCreate) for both prepaid and PAYG balances. For PAYG, prices are resolved internally from the active PaygActivation category prices.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**balance_id** | **str** |  | 
**items** | [**List[BalanceUsageItemCreate]**](BalanceUsageItemCreate.md) |  | [optional] [default to []]
**billing_status** | [**BalanceUsageStatus**](BalanceUsageStatus.md) |  | [optional] 
**timeout_seconds** | **int** | Timeout in seconds for this reservation. If None, uses balance&#39;s default_timeout_reservation. Cannot be higher than balance&#39;s max_timeout_reservation. (1h &#x3D; 3600 seconds, 1d &#x3D; 86400 seconds) | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_usage_reserve_create import BalanceUsageReserveCreate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageReserveCreate from a JSON string
balance_usage_reserve_create_instance = BalanceUsageReserveCreate.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageReserveCreate.to_json())

# convert the object into a dict
balance_usage_reserve_create_dict = balance_usage_reserve_create_instance.to_dict()
# create an instance of BalanceUsageReserveCreate from a dict
balance_usage_reserve_create_from_dict = BalanceUsageReserveCreate.from_dict(balance_usage_reserve_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


