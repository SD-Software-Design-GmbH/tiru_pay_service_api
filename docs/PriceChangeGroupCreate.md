# PriceChangeGroupCreate

Schema for creating a price change group with its changes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**effective_date** | **datetime** |  | [optional] 
**effective_date_new_customers** | **datetime** |  | 
**policy** | [**PriceChangePolicy**](PriceChangePolicy.md) |  | 
**changes** | [**List[ScheduledPriceChangeInput]**](ScheduledPriceChangeInput.md) |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.price_change_group_create import PriceChangeGroupCreate

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeGroupCreate from a JSON string
price_change_group_create_instance = PriceChangeGroupCreate.from_json(json)
# print the JSON string representation of the object
print(PriceChangeGroupCreate.to_json())

# convert the object into a dict
price_change_group_create_dict = price_change_group_create_instance.to_dict()
# create an instance of PriceChangeGroupCreate from a dict
price_change_group_create_from_dict = PriceChangeGroupCreate.from_dict(price_change_group_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


