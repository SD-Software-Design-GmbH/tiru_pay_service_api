# UserDetailedPublic

The UserDetailedPublic schema which is returned to the client if the user is requesting their own data or if an admin/service is requesting data of another user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**first_name** | **str** |  | 
**last_name** | **str** |  | 
**email** | **str** |  | 
**role** | [**UserRole**](UserRole.md) |  | 
**totp_enabled** | **bool** |  | 
**has_password** | **bool** | Whether the user has a password set | [optional] [default to False]
**testmode** | **bool** |  | 
**is_test_service_user** | **bool** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**customers** | [**List[CustomerPublic]**](CustomerPublic.md) |  | [optional] [default to []]
**services** | [**List[ServicePublicUser]**](ServicePublicUser.md) |  | [optional] [default to []]
**service_scopes** | **Dict[str, List[AdminScope]]** | Admin permissions per service id. Only set for admins; superadmins hold every permission and other roles hold none. | [optional] 

## Example

```python
from tiru_pay_service_api.models.user_detailed_public import UserDetailedPublic

# TODO update the JSON string below
json = "{}"
# create an instance of UserDetailedPublic from a JSON string
user_detailed_public_instance = UserDetailedPublic.from_json(json)
# print the JSON string representation of the object
print(UserDetailedPublic.to_json())

# convert the object into a dict
user_detailed_public_dict = user_detailed_public_instance.to_dict()
# create an instance of UserDetailedPublic from a dict
user_detailed_public_from_dict = UserDetailedPublic.from_dict(user_detailed_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


