# PaginatedResultPriceChangeGroupConsentPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[PriceChangeGroupConsentPublic]**](PriceChangeGroupConsentPublic.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_price_change_group_consent_public import PaginatedResultPriceChangeGroupConsentPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultPriceChangeGroupConsentPublic from a JSON string
paginated_result_price_change_group_consent_public_instance = PaginatedResultPriceChangeGroupConsentPublic.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultPriceChangeGroupConsentPublic.to_json())

# convert the object into a dict
paginated_result_price_change_group_consent_public_dict = paginated_result_price_change_group_consent_public_instance.to_dict()
# create an instance of PaginatedResultPriceChangeGroupConsentPublic from a dict
paginated_result_price_change_group_consent_public_from_dict = PaginatedResultPriceChangeGroupConsentPublic.from_dict(paginated_result_price_change_group_consent_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


