# BalanceUsagePublic

Schema for returning balance usage information to clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**title** | **str** |  | 
**description** | **str** |  | 
**balance_id** | **str** |  | 
**gross_cost** | **str** |  | 
**free_amount_applied** | **str** |  | 
**total_cost** | **str** |  | 
**currency_code** | **str** |  | 
**billing_status** | [**BalanceUsageStatus**](BalanceUsageStatus.md) |  | 
**billed_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.balance_usage_public import BalanceUsagePublic

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsagePublic from a JSON string
balance_usage_public_instance = BalanceUsagePublic.from_json(json)
# print the JSON string representation of the object
print(BalanceUsagePublic.to_json())

# convert the object into a dict
balance_usage_public_dict = balance_usage_public_instance.to_dict()
# create an instance of BalanceUsagePublic from a dict
balance_usage_public_from_dict = BalanceUsagePublic.from_dict(balance_usage_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


