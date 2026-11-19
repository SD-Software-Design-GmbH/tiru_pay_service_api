# ServicePublic

The Service schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**color** | **str** |  | [optional] 
**logo_file_id** | **str** |  | [optional] 
**invoicing_street** | **str** |  | [optional] 
**invoicing_postal_code** | **str** |  | [optional] 
**invoicing_city** | **str** |  | [optional] 
**invoicing_country_code** | **str** |  | [optional] 
**base_currency_code** | **str** | ISO 4217 currency of the service&#39;s base prices, implied by its invoicing country | 
**invoicing_email** | **str** |  | [optional] 
**invoicing_phone** | **str** |  | [optional] 
**invoicing_account_name** | **str** |  | [optional] 
**customer_mode** | [**ServiceCustomerMode**](ServiceCustomerMode.md) |  | 
**service_locale** | **str** |  | 
**default_url** | **str** |  | [optional] 
**organization_id** | **str** |  | 
**ext_invoicing_id** | **str** |  | 
**invoicing_provider_type** | [**InvoicingProviderType**](InvoicingProviderType.md) |  | [optional] 
**sev_desk_customer_category_field_id** | **str** |  | [optional] 
**sev_desk_contact_person_id** | **str** |  | [optional] 
**sev_desk_check_account_id** | **str** |  | [optional] 
**sev_desk_letterpaper_id** | **str** |  | [optional] 
**has_invoicing_api_token** | **bool** | Whether an invoicing API token is stored - the token itself is never returned | [optional] [default to False]
**invoicing_vat_id** | **str** |  | [optional] 
**invoicing_tax_id** | **str** |  | [optional] 
**invoicing_iban** | **str** |  | [optional] 
**invoicing_bic** | **str** |  | [optional] 
**invoicing_dunning_text** | **str** |  | [optional] 
**invoicing_locale** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.service_public import ServicePublic

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePublic from a JSON string
service_public_instance = ServicePublic.from_json(json)
# print the JSON string representation of the object
print(ServicePublic.to_json())

# convert the object into a dict
service_public_dict = service_public_instance.to_dict()
# create an instance of ServicePublic from a dict
service_public_from_dict = ServicePublic.from_dict(service_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


