# CustomerPublicLite

Minimal public view of a customer, e.g. the paying customer of an order or subscription.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**is_company** | **bool** |  | 
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**company_name** | **str** |  | [optional] 
**has_address** | **bool** | The customer has an address (street, postal_code, city), needed for invoices, offers and payment details. | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.customer_public_lite import CustomerPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerPublicLite from a JSON string
customer_public_lite_instance = CustomerPublicLite.from_json(json)
# print the JSON string representation of the object
print(CustomerPublicLite.to_json())

# convert the object into a dict
customer_public_lite_dict = customer_public_lite_instance.to_dict()
# create an instance of CustomerPublicLite from a dict
customer_public_lite_from_dict = CustomerPublicLite.from_dict(customer_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


