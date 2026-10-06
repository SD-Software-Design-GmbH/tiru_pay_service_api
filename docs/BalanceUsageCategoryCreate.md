# BalanceUsageCategoryCreate

Schema for creating a new balance usage category.  price_per_unit must be set for PREPAID balance types and must be omitted for PAYG balance types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**balance_type_id** | **str** |  | 
**price_per_unit** | [**PricePerUnit**](PricePerUnit.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_usage_category_create import BalanceUsageCategoryCreate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageCategoryCreate from a JSON string
balance_usage_category_create_instance = BalanceUsageCategoryCreate.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageCategoryCreate.to_json())

# convert the object into a dict
balance_usage_category_create_dict = balance_usage_category_create_instance.to_dict()
# create an instance of BalanceUsageCategoryCreate from a dict
balance_usage_category_create_from_dict = BalanceUsageCategoryCreate.from_dict(balance_usage_category_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


