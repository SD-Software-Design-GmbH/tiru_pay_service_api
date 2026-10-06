# BalanceUsageItemPublic

Schema for returning balance usage item information to clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**balance_usage_id** | **str** |  | 
**usage_category_id** | **str** |  | 
**units_used** | **str** |  | 
**cost** | **str** |  | 
**is_reservation** | **bool** |  | 
**created_at** | **datetime** |  | 
**usage_category** | [**BalanceUsageCategoryPublic**](BalanceUsageCategoryPublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.balance_usage_item_public import BalanceUsageItemPublic

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageItemPublic from a JSON string
balance_usage_item_public_instance = BalanceUsageItemPublic.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageItemPublic.to_json())

# convert the object into a dict
balance_usage_item_public_dict = balance_usage_item_public_instance.to_dict()
# create an instance of BalanceUsageItemPublic from a dict
balance_usage_item_public_from_dict = BalanceUsageItemPublic.from_dict(balance_usage_item_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


