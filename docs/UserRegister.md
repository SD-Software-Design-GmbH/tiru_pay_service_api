# UserRegister

Schema for registering a user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**first_name** | **str** |  | 
**last_name** | **str** |  | 
**email** | **str** |  | 
**password** | **str** | Password for the user. Must be at least 8 characters long. | [optional] 

## Example

```python
from tiru_pay_service_api.models.user_register import UserRegister

# TODO update the JSON string below
json = "{}"
# create an instance of UserRegister from a JSON string
user_register_instance = UserRegister.from_json(json)
# print the JSON string representation of the object
print(UserRegister.to_json())

# convert the object into a dict
user_register_dict = user_register_instance.to_dict()
# create an instance of UserRegister from a dict
user_register_from_dict = UserRegister.from_dict(user_register_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


