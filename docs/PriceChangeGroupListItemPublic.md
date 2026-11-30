# PriceChangeGroupListItemPublic

A price change group in the list, with what it changes and how its consents progress.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**effective_date** | **datetime** |  | [optional] 
**effective_date_new_customers** | **datetime** |  | 
**policy** | [**PriceChangePolicy**](PriceChangePolicy.md) |  | 
**status** | [**PriceChangeGroupStatus**](PriceChangeGroupStatus.md) |  | 
**service_id** | **str** |  | 
**created_at** | **datetime** |  | 
**change_count** | **int** | Prices and PAYG terms the group changes. | [optional] [default to 0]
**consent_counts** | [**ConsentCounts**](ConsentCounts.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.price_change_group_list_item_public import PriceChangeGroupListItemPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeGroupListItemPublic from a JSON string
price_change_group_list_item_public_instance = PriceChangeGroupListItemPublic.from_json(json)
# print the JSON string representation of the object
print(PriceChangeGroupListItemPublic.to_json())

# convert the object into a dict
price_change_group_list_item_public_dict = price_change_group_list_item_public_instance.to_dict()
# create an instance of PriceChangeGroupListItemPublic from a dict
price_change_group_list_item_public_from_dict = PriceChangeGroupListItemPublic.from_dict(price_change_group_list_item_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


