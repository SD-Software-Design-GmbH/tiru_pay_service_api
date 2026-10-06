# PaginatedResultCustomerPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[CustomerPublic]**](CustomerPublic.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_customer_public import PaginatedResultCustomerPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultCustomerPublic from a JSON string
paginated_result_customer_public_instance = PaginatedResultCustomerPublic.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultCustomerPublic.to_json())

# convert the object into a dict
paginated_result_customer_public_dict = paginated_result_customer_public_instance.to_dict()
# create an instance of PaginatedResultCustomerPublic from a dict
paginated_result_customer_public_from_dict = PaginatedResultCustomerPublic.from_dict(paginated_result_customer_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


