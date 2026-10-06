# ServicePaymentSettingsUpdate

Schema for updating a ServicePaymentSettings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mollie_enabled** | **bool** |  | [optional] 
**mollie_profile_id** | **str** |  | [optional] 
**stripe_enabled** | **bool** |  | [optional] 
**nemo_enabled** | **bool** |  | [optional] 
**paypal_enabled** | **bool** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.service_payment_settings_update import ServicePaymentSettingsUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePaymentSettingsUpdate from a JSON string
service_payment_settings_update_instance = ServicePaymentSettingsUpdate.from_json(json)
# print the JSON string representation of the object
print(ServicePaymentSettingsUpdate.to_json())

# convert the object into a dict
service_payment_settings_update_dict = service_payment_settings_update_instance.to_dict()
# create an instance of ServicePaymentSettingsUpdate from a dict
service_payment_settings_update_from_dict = ServicePaymentSettingsUpdate.from_dict(service_payment_settings_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


