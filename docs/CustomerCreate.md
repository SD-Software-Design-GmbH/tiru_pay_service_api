# CustomerCreate

The CustomerCreate schema which is used to create a new customer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**street** | **str** | Set together with city and postal_code. Required to be invoiced or to store payment details. | [optional] 
**city** | **str** | Set together with street and postal_code. | [optional] 
**postal_code** | **str** | Set together with street and city. | [optional] 
**email** | **str** |  | 
**ext_invoicing_id** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**locale** | **str** |  | [optional] [default to 'en']
**is_company** | **bool** |  | [optional] [default to False]
**company_name** | **str** |  | [optional] 
**company_vat_id** | **str** |  | [optional] 
**company_tax_exempt** | **bool** |  | [optional] [default to False]
**pp_customer_id** | **str** | ID of the corresponding customer in the payment processor | [optional] 
**trust_score** | **float** | Trust score between 0.0 and 100.0 with one decimal place | [optional] [default to 50.0]
**service_id** | **str** |  | 
**country_code** | **str** |  | 
**testmode** | **bool** | Only honored for ADMIN/SUPERADMIN callers - lets staff create a test customer directly (e.g. to test the admin frontend). A SERVICE-role caller&#39;s customers are always forced to match that caller&#39;s own real/test identity, regardless of this value. | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.customer_create import CustomerCreate

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerCreate from a JSON string
customer_create_instance = CustomerCreate.from_json(json)
# print the JSON string representation of the object
print(CustomerCreate.to_json())

# convert the object into a dict
customer_create_dict = customer_create_instance.to_dict()
# create an instance of CustomerCreate from a dict
customer_create_from_dict = CustomerCreate.from_dict(customer_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


