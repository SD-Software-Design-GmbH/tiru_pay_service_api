# PriceChangeGroupUpdate

Schema for updating a draft price change group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**effective_date** | **datetime** |  | [optional] 
**effective_date_new_customers** | **datetime** |  | [optional] 
**policy** | [**PriceChangePolicy**](PriceChangePolicy.md) |  | [optional] 
**changes** | [**List[ScheduledPriceChangeInput]**](ScheduledPriceChangeInput.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.price_change_group_update import PriceChangeGroupUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeGroupUpdate from a JSON string
price_change_group_update_instance = PriceChangeGroupUpdate.from_json(json)
# print the JSON string representation of the object
print(PriceChangeGroupUpdate.to_json())

# convert the object into a dict
price_change_group_update_dict = price_change_group_update_instance.to_dict()
# create an instance of PriceChangeGroupUpdate from a dict
price_change_group_update_from_dict = PriceChangeGroupUpdate.from_dict(price_change_group_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


