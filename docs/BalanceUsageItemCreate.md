# BalanceUsageItemCreate

Schema for creating a balance usage item.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**usage_category_id** | **str** |  | 
**units_used** | [**UnitsUsed**](UnitsUsed.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_usage_item_create import BalanceUsageItemCreate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageItemCreate from a JSON string
balance_usage_item_create_instance = BalanceUsageItemCreate.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageItemCreate.to_json())

# convert the object into a dict
balance_usage_item_create_dict = balance_usage_item_create_instance.to_dict()
# create an instance of BalanceUsageItemCreate from a dict
balance_usage_item_create_from_dict = BalanceUsageItemCreate.from_dict(balance_usage_item_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


