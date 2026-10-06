# ServicePaymentMethodConfigCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** |  | 
**payment_method_id** | **str** |  | 
**order_type** | [**OrderType**](OrderType.md) |  | [optional] 
**activate_features_on** | [**ActivateFeaturesOn**](ActivateFeaturesOn.md) |  | [optional] 
**payment_due_days** | **int** |  | [optional] [default to 14]
**grace_period_days** | **int** |  | [optional] [default to 0]

## Example

```python
from tiru_pay_service_api.models.service_payment_method_config_create import ServicePaymentMethodConfigCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePaymentMethodConfigCreate from a JSON string
service_payment_method_config_create_instance = ServicePaymentMethodConfigCreate.from_json(json)
# print the JSON string representation of the object
print(ServicePaymentMethodConfigCreate.to_json())

# convert the object into a dict
service_payment_method_config_create_dict = service_payment_method_config_create_instance.to_dict()
# create an instance of ServicePaymentMethodConfigCreate from a dict
service_payment_method_config_create_from_dict = ServicePaymentMethodConfigCreate.from_dict(service_payment_method_config_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


