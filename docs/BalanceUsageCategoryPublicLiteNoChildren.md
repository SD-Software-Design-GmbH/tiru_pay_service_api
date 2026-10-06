# BalanceUsageCategoryPublicLiteNoChildren

Lite schema for returning balance usage category information to clients with no children.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**balance_type_id** | **str** |  | 
**price_per_unit** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.balance_usage_category_public_lite_no_children import BalanceUsageCategoryPublicLiteNoChildren

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUsageCategoryPublicLiteNoChildren from a JSON string
balance_usage_category_public_lite_no_children_instance = BalanceUsageCategoryPublicLiteNoChildren.from_json(json)
# print the JSON string representation of the object
print(BalanceUsageCategoryPublicLiteNoChildren.to_json())

# convert the object into a dict
balance_usage_category_public_lite_no_children_dict = balance_usage_category_public_lite_no_children_instance.to_dict()
# create an instance of BalanceUsageCategoryPublicLiteNoChildren from a dict
balance_usage_category_public_lite_no_children_from_dict = BalanceUsageCategoryPublicLiteNoChildren.from_dict(balance_usage_category_public_lite_no_children_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


