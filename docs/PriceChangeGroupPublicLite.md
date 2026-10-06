# PriceChangeGroupPublicLite

Lightweight representation of a price change group.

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

## Example

```python
from tiru_pay_service_api.models.price_change_group_public_lite import PriceChangeGroupPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeGroupPublicLite from a JSON string
price_change_group_public_lite_instance = PriceChangeGroupPublicLite.from_json(json)
# print the JSON string representation of the object
print(PriceChangeGroupPublicLite.to_json())

# convert the object into a dict
price_change_group_public_lite_dict = price_change_group_public_lite_instance.to_dict()
# create an instance of PriceChangeGroupPublicLite from a dict
price_change_group_public_lite_from_dict = PriceChangeGroupPublicLite.from_dict(price_change_group_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


