# PaygPlanPublicLite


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

## Example

```python
from tiru_pay_service_api.models.payg_plan_public_lite import PaygPlanPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPublicLite from a JSON string
payg_plan_public_lite_instance = PaygPlanPublicLite.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPublicLite.to_json())

# convert the object into a dict
payg_plan_public_lite_dict = payg_plan_public_lite_instance.to_dict()
# create an instance of PaygPlanPublicLite from a dict
payg_plan_public_lite_from_dict = PaygPlanPublicLite.from_dict(payg_plan_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


