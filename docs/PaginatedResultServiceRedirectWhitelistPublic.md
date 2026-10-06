# PaginatedResultServiceRedirectWhitelistPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[ServiceRedirectWhitelistPublic]**](ServiceRedirectWhitelistPublic.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_service_redirect_whitelist_public import PaginatedResultServiceRedirectWhitelistPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultServiceRedirectWhitelistPublic from a JSON string
paginated_result_service_redirect_whitelist_public_instance = PaginatedResultServiceRedirectWhitelistPublic.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultServiceRedirectWhitelistPublic.to_json())

# convert the object into a dict
paginated_result_service_redirect_whitelist_public_dict = paginated_result_service_redirect_whitelist_public_instance.to_dict()
# create an instance of PaginatedResultServiceRedirectWhitelistPublic from a dict
paginated_result_service_redirect_whitelist_public_from_dict = PaginatedResultServiceRedirectWhitelistPublic.from_dict(paginated_result_service_redirect_whitelist_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


