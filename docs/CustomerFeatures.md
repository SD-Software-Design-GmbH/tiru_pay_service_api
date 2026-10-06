# CustomerFeatures

All current features of one customer, as part of a batch response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_id** | **str** |  | 
**features** | [**List[CustomerFeatureQuantity]**](CustomerFeatureQuantity.md) |  | 

## Example

```python
from tiru_pay_service_api.models.customer_features import CustomerFeatures

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerFeatures from a JSON string
customer_features_instance = CustomerFeatures.from_json(json)
# print the JSON string representation of the object
print(CustomerFeatures.to_json())

# convert the object into a dict
customer_features_dict = customer_features_instance.to_dict()
# create an instance of CustomerFeatures from a dict
customer_features_from_dict = CustomerFeatures.from_dict(customer_features_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


