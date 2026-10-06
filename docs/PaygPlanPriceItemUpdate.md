# PaygPlanPriceItemUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**price_per_unit** | [**PricePerUnit**](PricePerUnit.md) |  | [optional] 
**tax_category_id** | **str** |  | [optional] 
**monthly_free_units** | [**MonthlyFreeUnits**](MonthlyFreeUnits.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_price_item_update import PaygPlanPriceItemUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPriceItemUpdate from a JSON string
payg_plan_price_item_update_instance = PaygPlanPriceItemUpdate.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPriceItemUpdate.to_json())

# convert the object into a dict
payg_plan_price_item_update_dict = payg_plan_price_item_update_instance.to_dict()
# create an instance of PaygPlanPriceItemUpdate from a dict
payg_plan_price_item_update_from_dict = PaygPlanPriceItemUpdate.from_dict(payg_plan_price_item_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


