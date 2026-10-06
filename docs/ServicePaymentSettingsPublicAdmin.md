# ServicePaymentSettingsPublicAdmin

Schema for admin view of ServicePaymentSettings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mollie_enabled** | **bool** |  | 
**mollie_profile_id** | **str** |  | [optional] 
**stripe_enabled** | **bool** |  | 
**nemo_enabled** | **bool** |  | 
**paypal_enabled** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.service_payment_settings_public_admin import ServicePaymentSettingsPublicAdmin

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePaymentSettingsPublicAdmin from a JSON string
service_payment_settings_public_admin_instance = ServicePaymentSettingsPublicAdmin.from_json(json)
# print the JSON string representation of the object
print(ServicePaymentSettingsPublicAdmin.to_json())

# convert the object into a dict
service_payment_settings_public_admin_dict = service_payment_settings_public_admin_instance.to_dict()
# create an instance of ServicePaymentSettingsPublicAdmin from a dict
service_payment_settings_public_admin_from_dict = ServicePaymentSettingsPublicAdmin.from_dict(service_payment_settings_public_admin_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


