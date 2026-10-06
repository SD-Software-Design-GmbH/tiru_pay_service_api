# JWTProvisioningAuthCodeResponse

Represents the response for a JWT provisioning auth code request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** | User id of the user | [optional] 
**code** | **str** | The auth code to exchange for a JWT token | [optional] 
**service_id** | **str** | The service for which this auth code is valid | [optional] 
**expires_in** | **int** | Expiration time of this exchange request | [optional] 

## Example

```python
from tiru_pay_service_api.models.jwt_provisioning_auth_code_response import JWTProvisioningAuthCodeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of JWTProvisioningAuthCodeResponse from a JSON string
jwt_provisioning_auth_code_response_instance = JWTProvisioningAuthCodeResponse.from_json(json)
# print the JSON string representation of the object
print(JWTProvisioningAuthCodeResponse.to_json())

# convert the object into a dict
jwt_provisioning_auth_code_response_dict = jwt_provisioning_auth_code_response_instance.to_dict()
# create an instance of JWTProvisioningAuthCodeResponse from a dict
jwt_provisioning_auth_code_response_from_dict = JWTProvisioningAuthCodeResponse.from_dict(jwt_provisioning_auth_code_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


