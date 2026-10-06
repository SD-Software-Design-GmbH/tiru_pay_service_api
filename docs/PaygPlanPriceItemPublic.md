# PaygPlanPriceItemPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**payg_plan_price_id** | **str** |  | 
**usage_category_id** | **str** |  | 
**price_per_unit** | **str** |  | 
**tax_category_id** | **str** |  | 
**monthly_free_units** | **str** |  | 
**usage_category** | [**BalanceUsageCategoryPublicLiteNoChildren**](BalanceUsageCategoryPublicLiteNoChildren.md) |  | [optional] 
**tax_category** | [**TaxCategoryPublic**](TaxCategoryPublic.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_price_item_public import PaygPlanPriceItemPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPriceItemPublic from a JSON string
payg_plan_price_item_public_instance = PaygPlanPriceItemPublic.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPriceItemPublic.to_json())

# convert the object into a dict
payg_plan_price_item_public_dict = payg_plan_price_item_public_instance.to_dict()
# create an instance of PaygPlanPriceItemPublic from a dict
payg_plan_price_item_public_from_dict = PaygPlanPriceItemPublic.from_dict(payg_plan_price_item_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


