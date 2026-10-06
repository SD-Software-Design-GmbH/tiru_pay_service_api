# CustomerFeaturesBatch

A page of customers with their current features.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Total number of customers matching the given criteria | 
**items** | [**List[CustomerFeatures]**](CustomerFeatures.md) | Customers on this page, oldest first. Customers without features have an empty list. | 
**features** | [**Dict[str, FeaturePublic]**](FeaturePublic.md) | Details of every feature referenced on this page, keyed by feature id | 

## Example

```python
from tiru_pay_service_api.models.customer_features_batch import CustomerFeaturesBatch

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerFeaturesBatch from a JSON string
customer_features_batch_instance = CustomerFeaturesBatch.from_json(json)
# print the JSON string representation of the object
print(CustomerFeaturesBatch.to_json())

# convert the object into a dict
customer_features_batch_dict = customer_features_batch_instance.to_dict()
# create an instance of CustomerFeaturesBatch from a dict
customer_features_batch_from_dict = CustomerFeaturesBatch.from_dict(customer_features_batch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


