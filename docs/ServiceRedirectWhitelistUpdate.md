# ServiceRedirectWhitelistUpdate

Schema for updating a redirect whitelist entry.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**label** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.service_redirect_whitelist_update import ServiceRedirectWhitelistUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceRedirectWhitelistUpdate from a JSON string
service_redirect_whitelist_update_instance = ServiceRedirectWhitelistUpdate.from_json(json)
# print the JSON string representation of the object
print(ServiceRedirectWhitelistUpdate.to_json())

# convert the object into a dict
service_redirect_whitelist_update_dict = service_redirect_whitelist_update_instance.to_dict()
# create an instance of ServiceRedirectWhitelistUpdate from a dict
service_redirect_whitelist_update_from_dict = ServiceRedirectWhitelistUpdate.from_dict(service_redirect_whitelist_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


