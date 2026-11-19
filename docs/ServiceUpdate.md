# ServiceUpdate

The ServiceUpdate schema which is used to update an existing service.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**logo_file_id** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**color** | **str** |  | [optional] 
**ext_invoicing_id** | **str** |  | [optional] 
**service_code** | **str** |  | [optional] 
**customer_mode** | [**ServiceCustomerMode**](ServiceCustomerMode.md) |  | [optional] 
**order_custom_text** | **str** |  | [optional] 
**order_number_template** | [**OrderNumberTemplate**](OrderNumberTemplate.md) |  | [optional] 
**invoicing_provider_type** | [**InvoicingProviderType**](InvoicingProviderType.md) |  | [optional] 
**invoicing_api_token** | **str** |  | [optional] 
**sev_desk_customer_category_field_id** | **str** |  | [optional] 
**sev_desk_contact_person_id** | **str** |  | [optional] 
**sev_desk_check_account_id** | **str** |  | [optional] 
**sev_desk_letterpaper_id** | **str** |  | [optional] 
**invoicing_street** | **str** |  | [optional] 
**invoicing_postal_code** | **str** |  | [optional] 
**invoicing_city** | **str** |  | [optional] 
**invoicing_country_code** | **str** |  | [optional] 
**invoicing_email** | **str** |  | [optional] 
**invoicing_vat_id** | **str** |  | [optional] 
**invoicing_tax_id** | **str** |  | [optional] 
**invoicing_iban** | **str** |  | [optional] 
**invoicing_bic** | **str** |  | [optional] 
**invoicing_account_name** | **str** |  | [optional] 
**invoicing_phone** | **str** |  | [optional] 
**invoicing_dunning_text** | **str** |  | [optional] 
**invoicing_locale** | **str** |  | [optional] 
**service_locale** | **str** |  | [optional] 
**default_url** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.service_update import ServiceUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceUpdate from a JSON string
service_update_instance = ServiceUpdate.from_json(json)
# print the JSON string representation of the object
print(ServiceUpdate.to_json())

# convert the object into a dict
service_update_dict = service_update_instance.to_dict()
# create an instance of ServiceUpdate from a dict
service_update_from_dict = ServiceUpdate.from_dict(service_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


