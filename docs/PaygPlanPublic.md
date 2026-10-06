# PaygPlanPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**balance_type_id** | **str** |  | 
**name** | **str** |  | 
**unit_scale** | **int** |  | 
**monthly_free_amount** | **str** |  | 
**limit_payg** | **str** |  | 
**monthly_free_units** | **str** |  | 
**is_active** | **bool** |  | 
**description** | **str** |  | 
**prices** | [**List[PaygPlanPricePublic]**](PaygPlanPricePublic.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_public import PaygPlanPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPublic from a JSON string
payg_plan_public_instance = PaygPlanPublic.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPublic.to_json())

# convert the object into a dict
payg_plan_public_dict = payg_plan_public_instance.to_dict()
# create an instance of PaygPlanPublic from a dict
payg_plan_public_from_dict = PaygPlanPublic.from_dict(payg_plan_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


