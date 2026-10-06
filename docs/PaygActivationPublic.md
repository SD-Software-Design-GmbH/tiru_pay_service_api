# PaygActivationPublic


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
**article_payg_activation_id** | **str** |  | 
**order_position_id** | **str** |  | 
**status** | [**PaygActivationStatus**](PaygActivationStatus.md) |  | 
**category_prices** | [**List[PaygActivationCategoryPricePublic]**](PaygActivationCategoryPricePublic.md) |  | [optional] [default to []]

## Example

```python
from tiru_pay_service_api.models.payg_activation_public import PaygActivationPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaygActivationPublic from a JSON string
payg_activation_public_instance = PaygActivationPublic.from_json(json)
# print the JSON string representation of the object
print(PaygActivationPublic.to_json())

# convert the object into a dict
payg_activation_public_dict = payg_activation_public_instance.to_dict()
# create an instance of PaygActivationPublic from a dict
payg_activation_public_from_dict = PaygActivationPublic.from_dict(payg_activation_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


