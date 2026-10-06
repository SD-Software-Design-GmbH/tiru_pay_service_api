# PaygActivationPublicLite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**balance_id** | **str** |  | 
**payg_plan_id** | **str** |  | 
**monthly_free_amount** | **str** |  | 
**limit_payg** | **str** |  | 
**monthly_free_units** | **str** |  | 
**currency_code** | **str** |  | 
**unit_scale** | **int** |  | 
**activated_at** | **datetime** |  | 
**cancelled_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.payg_activation_public_lite import PaygActivationPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PaygActivationPublicLite from a JSON string
payg_activation_public_lite_instance = PaygActivationPublicLite.from_json(json)
# print the JSON string representation of the object
print(PaygActivationPublicLite.to_json())

# convert the object into a dict
payg_activation_public_lite_dict = payg_activation_public_lite_instance.to_dict()
# create an instance of PaygActivationPublicLite from a dict
payg_activation_public_lite_from_dict = PaygActivationPublicLite.from_dict(payg_activation_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


