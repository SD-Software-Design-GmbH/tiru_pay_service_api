# ServicePublicUser

The Service Schema which is returned to Users with role USER or non authenticated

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

## Example

```python
from tiru_pay_service_api.models.service_public_user import ServicePublicUser

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePublicUser from a JSON string
service_public_user_instance = ServicePublicUser.from_json(json)
# print the JSON string representation of the object
print(ServicePublicUser.to_json())

# convert the object into a dict
service_public_user_dict = service_public_user_instance.to_dict()
# create an instance of ServicePublicUser from a dict
service_public_user_from_dict = ServicePublicUser.from_dict(service_public_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


