# ServicePaymentMethodConfigUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**activate_features_on** | [**ActivateFeaturesOn**](ActivateFeaturesOn.md) |  | [optional] 
**payment_due_days** | **int** |  | [optional] 
**grace_period_days** | **int** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.service_payment_method_config_update import ServicePaymentMethodConfigUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePaymentMethodConfigUpdate from a JSON string
service_payment_method_config_update_instance = ServicePaymentMethodConfigUpdate.from_json(json)
# print the JSON string representation of the object
print(ServicePaymentMethodConfigUpdate.to_json())

# convert the object into a dict
service_payment_method_config_update_dict = service_payment_method_config_update_instance.to_dict()
# create an instance of ServicePaymentMethodConfigUpdate from a dict
service_payment_method_config_update_from_dict = ServicePaymentMethodConfigUpdate.from_dict(service_payment_method_config_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


