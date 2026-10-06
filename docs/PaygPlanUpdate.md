# PaygPlanUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**monthly_free_amount** | [**MonthlyFreeAmount**](MonthlyFreeAmount.md) |  | [optional] 
**limit_payg** | [**LimitPayg**](LimitPayg.md) |  | [optional] 
**monthly_free_units** | [**MonthlyFreeUnits**](MonthlyFreeUnits.md) |  | [optional] 
**unit_scale** | **int** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_update import PaygPlanUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanUpdate from a JSON string
payg_plan_update_instance = PaygPlanUpdate.from_json(json)
# print the JSON string representation of the object
print(PaygPlanUpdate.to_json())

# convert the object into a dict
payg_plan_update_dict = payg_plan_update_instance.to_dict()
# create an instance of PaygPlanUpdate from a dict
payg_plan_update_from_dict = PaygPlanUpdate.from_dict(payg_plan_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


