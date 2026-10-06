# ServiceRedirectWhitelistPublic

Public schema for a redirect whitelist entry.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | The ID of the service this whitelist entry is associated with. | 
**url** | **str** | The whitelisted URL (https:// required unless REQUIRE_HTTPS_REDIRECTS is disabled). Only its origin (scheme+host+port) is matched at runtime. | 
**label** | **str** | Optional human-readable label. | [optional] 
**is_active** | **bool** | Whether this whitelist entry is active or not. | [optional] [default to True]
**id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.service_redirect_whitelist_public import ServiceRedirectWhitelistPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceRedirectWhitelistPublic from a JSON string
service_redirect_whitelist_public_instance = ServiceRedirectWhitelistPublic.from_json(json)
# print the JSON string representation of the object
print(ServiceRedirectWhitelistPublic.to_json())

# convert the object into a dict
service_redirect_whitelist_public_dict = service_redirect_whitelist_public_instance.to_dict()
# create an instance of ServiceRedirectWhitelistPublic from a dict
service_redirect_whitelist_public_from_dict = ServiceRedirectWhitelistPublic.from_dict(service_redirect_whitelist_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


