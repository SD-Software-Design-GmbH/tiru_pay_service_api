# BodyCreateUserService


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_register** | [**UserRegister**](UserRegister.md) |  | 
**unique_partner_id** | **str** | Partner-unique ID for the mapping | 
**service_id** | **str** | Target service (admins/superadmins) | [optional] 
**testmode** | **bool** | Only for admins/superadmins to create testmode users. Else the testmode flag of the service user is used to determine the testmode flag of the new user. | [optional] 

## Example

```python
from tiru_pay_service_api.models.body_create_user_service import BodyCreateUserService

# TODO update the JSON string below
json = "{}"
# create an instance of BodyCreateUserService from a JSON string
body_create_user_service_instance = BodyCreateUserService.from_json(json)
# print the JSON string representation of the object
print(BodyCreateUserService.to_json())

# convert the object into a dict
body_create_user_service_dict = body_create_user_service_instance.to_dict()
# create an instance of BodyCreateUserService from a dict
body_create_user_service_from_dict = BodyCreateUserService.from_dict(body_create_user_service_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


