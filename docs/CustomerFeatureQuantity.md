# CustomerFeatureQuantity

The current quantity of one feature for a customer, as part of a batch response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**internal_name** | **str** |  | 
**quantity** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.customer_feature_quantity import CustomerFeatureQuantity

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerFeatureQuantity from a JSON string
customer_feature_quantity_instance = CustomerFeatureQuantity.from_json(json)
# print the JSON string representation of the object
print(CustomerFeatureQuantity.to_json())

# convert the object into a dict
customer_feature_quantity_dict = customer_feature_quantity_instance.to_dict()
# create an instance of CustomerFeatureQuantity from a dict
customer_feature_quantity_from_dict = CustomerFeatureQuantity.from_dict(customer_feature_quantity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


