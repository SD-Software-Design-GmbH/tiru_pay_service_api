# ServicePaymentMethodConfigPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**service_id** | **str** |  | 
**payment_method_id** | **str** |  | 
**order_type** | [**OrderType**](OrderType.md) |  | 
**activate_features_on** | [**ActivateFeaturesOn**](ActivateFeaturesOn.md) |  | 
**payment_due_days** | **int** |  | 
**grace_period_days** | **int** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.service_payment_method_config_public import ServicePaymentMethodConfigPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePaymentMethodConfigPublic from a JSON string
service_payment_method_config_public_instance = ServicePaymentMethodConfigPublic.from_json(json)
# print the JSON string representation of the object
print(ServicePaymentMethodConfigPublic.to_json())

# convert the object into a dict
service_payment_method_config_public_dict = service_payment_method_config_public_instance.to_dict()
# create an instance of ServicePaymentMethodConfigPublic from a dict
service_payment_method_config_public_from_dict = ServicePaymentMethodConfigPublic.from_dict(service_payment_method_config_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


