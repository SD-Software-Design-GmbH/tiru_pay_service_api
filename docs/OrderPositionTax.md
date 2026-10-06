# OrderPositionTax

Tax log for an order position for a specific country. Captures the applicable tax category, rate and calculated tax value at the time of purchase. One entry per order position per country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_position_id** | **str** |  | 
**country_code** | **str** |  | 
**tax_category_id** | **str** |  | 
**tax_rate** | **float** | Tax rate as percentage at time of purchase (e.g., 19.0 for 19%) | 
**tax_value** | **str** | Calculated tax amount for this position in this country | 
**status** | [**TaxStatus**](TaxStatus.md) |  | [optional] 
**invoice_date** | **datetime** | Date when invoice became active and tax liability was established (Order -&gt; PENDING) | [optional] 
**refund_date** | **datetime** | Date when tax was refunded or revoked (Status -&gt; REFUND_*/REVOKED*/CANCELLED) | [optional] 
**id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.order_position_tax import OrderPositionTax

# TODO update the JSON string below
json = "{}"
# create an instance of OrderPositionTax from a JSON string
order_position_tax_instance = OrderPositionTax.from_json(json)
# print the JSON string representation of the object
print(OrderPositionTax.to_json())

# convert the object into a dict
order_position_tax_dict = order_position_tax_instance.to_dict()
# create an instance of OrderPositionTax from a dict
order_position_tax_from_dict = OrderPositionTax.from_dict(order_position_tax_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


