# AuthorizeMollieResponse

The response schema for the Mollie OAuth authorization endpoint, containing the authorization URL to redirect the user to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorization_url** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.authorize_mollie_response import AuthorizeMollieResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorizeMollieResponse from a JSON string
authorize_mollie_response_instance = AuthorizeMollieResponse.from_json(json)
# print the JSON string representation of the object
print(AuthorizeMollieResponse.to_json())

# convert the object into a dict
authorize_mollie_response_dict = authorize_mollie_response_instance.to_dict()
# create an instance of AuthorizeMollieResponse from a dict
authorize_mollie_response_from_dict = AuthorizeMollieResponse.from_dict(authorize_mollie_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


