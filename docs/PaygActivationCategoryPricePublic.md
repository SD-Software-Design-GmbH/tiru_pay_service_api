# PaygActivationCategoryPricePublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**payg_activation_id** | **str** |  | 
**usage_category_id** | **str** |  | 
**price_per_unit** | **str** |  | 
**monthly_free_units** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.payg_activation_category_price_public import PaygActivationCategoryPricePublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaygActivationCategoryPricePublic from a JSON string
payg_activation_category_price_public_instance = PaygActivationCategoryPricePublic.from_json(json)
# print the JSON string representation of the object
print(PaygActivationCategoryPricePublic.to_json())

# convert the object into a dict
payg_activation_category_price_public_dict = payg_activation_category_price_public_instance.to_dict()
# create an instance of PaygActivationCategoryPricePublic from a dict
payg_activation_category_price_public_from_dict = PaygActivationCategoryPricePublic.from_dict(payg_activation_category_price_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


