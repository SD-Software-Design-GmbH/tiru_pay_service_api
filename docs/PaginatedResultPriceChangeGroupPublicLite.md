# PaginatedResultPriceChangeGroupPublicLite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[PriceChangeGroupPublicLite]**](PriceChangeGroupPublicLite.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_price_change_group_public_lite import PaginatedResultPriceChangeGroupPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultPriceChangeGroupPublicLite from a JSON string
paginated_result_price_change_group_public_lite_instance = PaginatedResultPriceChangeGroupPublicLite.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultPriceChangeGroupPublicLite.to_json())

# convert the object into a dict
paginated_result_price_change_group_public_lite_dict = paginated_result_price_change_group_public_lite_instance.to_dict()
# create an instance of PaginatedResultPriceChangeGroupPublicLite from a dict
paginated_result_price_change_group_public_lite_from_dict = PaginatedResultPriceChangeGroupPublicLite.from_dict(paginated_result_price_change_group_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


