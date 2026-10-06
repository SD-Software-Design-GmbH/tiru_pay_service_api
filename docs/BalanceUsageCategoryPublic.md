# BalanceUsageCategoryPublic

Schema for returning balance usage category information to clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**balance_type_id** | **str** |  | 
**price_per_unit** | **str** |  | 
**payg_plan_price_items** | [**List[PaygPlanPriceItemPublic]**](PaygPlanPriceItemPublic.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.balance_usage_category_public import BalanceUsageCategoryPublic

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageCategoryPublic from a JSON string
balance_usage_category_public_instance = BalanceUsageCategoryPublic.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageCategoryPublic.to_json())

# convert the object into a dict
balance_usage_category_public_dict = balance_usage_category_public_instance.to_dict()
# create an instance of BalanceUsageCategoryPublic from a dict
balance_usage_category_public_from_dict = BalanceUsageCategoryPublic.from_dict(balance_usage_category_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


