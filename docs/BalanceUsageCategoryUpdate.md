# BalanceUsageCategoryUpdate

Schema for updating an existing balance usage category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**price_per_unit** | [**PricePerUnit**](PricePerUnit.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_usage_category_update import BalanceUsageCategoryUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageCategoryUpdate from a JSON string
balance_usage_category_update_instance = BalanceUsageCategoryUpdate.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageCategoryUpdate.to_json())

# convert the object into a dict
balance_usage_category_update_dict = balance_usage_category_update_instance.to_dict()
# create an instance of BalanceUsageCategoryUpdate from a dict
balance_usage_category_update_from_dict = BalanceUsageCategoryUpdate.from_dict(balance_usage_category_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


