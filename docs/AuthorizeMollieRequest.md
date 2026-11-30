# AuthorizeMollieRequest

Request schema for the OAuth authorization endpoint. The redirect_path is optional and defaults to /settings if not provided.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redirect_path** | **str** | Path in the frontend, e.g. /settings. | [optional] 

## Example

```python
from tiru_pay_service_api.models.authorize_mollie_request import AuthorizeMollieRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorizeMollieRequest from a JSON string
authorize_mollie_request_instance = AuthorizeMollieRequest.from_json(json)
# print the JSON string representation of the object
print(AuthorizeMollieRequest.to_json())

# convert the object into a dict
authorize_mollie_request_dict = authorize_mollie_request_instance.to_dict()
# create an instance of AuthorizeMollieRequest from a dict
authorize_mollie_request_from_dict = AuthorizeMollieRequest.from_dict(authorize_mollie_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


