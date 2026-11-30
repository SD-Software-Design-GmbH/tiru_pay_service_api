# PaginatedResultPriceChangeGroupListItemPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[PriceChangeGroupListItemPublic]**](PriceChangeGroupListItemPublic.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_price_change_group_list_item_public import PaginatedResultPriceChangeGroupListItemPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultPriceChangeGroupListItemPublic from a JSON string
paginated_result_price_change_group_list_item_public_instance = PaginatedResultPriceChangeGroupListItemPublic.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultPriceChangeGroupListItemPublic.to_json())

# convert the object into a dict
paginated_result_price_change_group_list_item_public_dict = paginated_result_price_change_group_list_item_public_instance.to_dict()
# create an instance of PaginatedResultPriceChangeGroupListItemPublic from a dict
paginated_result_price_change_group_list_item_public_from_dict = PaginatedResultPriceChangeGroupListItemPublic.from_dict(paginated_result_price_change_group_list_item_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


