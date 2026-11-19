# OrderPositionUpdate

Schema for updating an existing OrderPosition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**tax_category_id** | **str** |  | [optional] 
**quantity** | [**Quantity1**](Quantity1.md) |  | [optional] 
**unit_price** | [**UnitPrice**](UnitPrice.md) |  | [optional] 
**unit_price_after_trial** | [**UnitPriceAfterTrial**](UnitPriceAfterTrial.md) |  | [optional] 
**sort_order** | **int** |  | [optional] 
**overwrite_name** | **str** |  | [optional] 
**overwrite_description** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.order_position_update import OrderPositionUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of OrderPositionUpdate from a JSON string
order_position_update_instance = OrderPositionUpdate.from_json(json)
# print the JSON string representation of the object
print(OrderPositionUpdate.to_json())

# convert the object into a dict
order_position_update_dict = order_position_update_instance.to_dict()
# create an instance of OrderPositionUpdate from a dict
order_position_update_from_dict = OrderPositionUpdate.from_dict(order_position_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


