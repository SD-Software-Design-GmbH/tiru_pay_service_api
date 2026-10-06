# PaygPlanPricePublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**payg_plan_id** | **str** |  | 
**country_code** | **str** |  | 
**monthly_free_amount** | **str** |  | 
**limit_payg** | **str** |  | 
**monthly_free_units** | **str** |  | 
**items** | [**List[PaygPlanPriceItemPublic]**](PaygPlanPriceItemPublic.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_price_public import PaygPlanPricePublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPricePublic from a JSON string
payg_plan_price_public_instance = PaygPlanPricePublic.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPricePublic.to_json())

# convert the object into a dict
payg_plan_price_public_dict = payg_plan_price_public_instance.to_dict()
# create an instance of PaygPlanPricePublic from a dict
payg_plan_price_public_from_dict = PaygPlanPricePublic.from_dict(payg_plan_price_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


