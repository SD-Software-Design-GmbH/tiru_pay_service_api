# PaygPlanCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**balance_type_id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**monthly_free_amount** | [**MonthlyFreeAmount**](MonthlyFreeAmount.md) |  | [optional] 
**limit_payg** | [**LimitPayg**](LimitPayg.md) |  | [optional] 
**monthly_free_units** | [**MonthlyFreeUnits**](MonthlyFreeUnits.md) |  | [optional] 
**unit_scale** | **int** |  | [optional] [default to 1]
**is_active** | **bool** |  | [optional] [default to True]
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_create import PaygPlanCreate

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanCreate from a JSON string
payg_plan_create_instance = PaygPlanCreate.from_json(json)
# print the JSON string representation of the object
print(PaygPlanCreate.to_json())

# convert the object into a dict
payg_plan_create_dict = payg_plan_create_instance.to_dict()
# create an instance of PaygPlanCreate from a dict
payg_plan_create_from_dict = PaygPlanCreate.from_dict(payg_plan_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


