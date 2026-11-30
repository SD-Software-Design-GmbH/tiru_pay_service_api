# ItemImpact

How many subscriptions a changed article or extension reaches.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**PriceChangeImpactTargetKind**](PriceChangeImpactTargetKind.md) |  | 
**item_id** | **str** |  | 
**item_name** | **str** |  | 
**affected_subscriptions** | **int** |  | [optional] [default to 0]
**affected_customers** | **int** |  | [optional] [default to 0]

## Example

```python
from tiru_pay_service_api.models.item_impact import ItemImpact

# TODO update the JSON string below
json = "{}"
# create an instance of ItemImpact from a JSON string
item_impact_instance = ItemImpact.from_json(json)
# print the JSON string representation of the object
print(ItemImpact.to_json())

# convert the object into a dict
item_impact_dict = item_impact_instance.to_dict()
# create an instance of ItemImpact from a dict
item_impact_from_dict = ItemImpact.from_dict(item_impact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


