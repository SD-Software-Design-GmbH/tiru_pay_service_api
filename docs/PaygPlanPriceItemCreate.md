# PaygPlanPriceItemCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**usage_category_id** | **str** |  | 
**price_per_unit** | [**PricePerUnit1**](PricePerUnit1.md) |  | 
**tax_category_id** | **str** |  | 
**monthly_free_units** | [**MonthlyFreeUnits**](MonthlyFreeUnits.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_price_item_create import PaygPlanPriceItemCreate

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPriceItemCreate from a JSON string
payg_plan_price_item_create_instance = PaygPlanPriceItemCreate.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPriceItemCreate.to_json())

# convert the object into a dict
payg_plan_price_item_create_dict = payg_plan_price_item_create_instance.to_dict()
# create an instance of PaygPlanPriceItemCreate from a dict
payg_plan_price_item_create_from_dict = PaygPlanPriceItemCreate.from_dict(payg_plan_price_item_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


