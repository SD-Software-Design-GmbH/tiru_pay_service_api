# CustomerPublic

The CustomerPublic schema which is returned to the client.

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
**locale** | **str** |  | 
**is_company** | **bool** |  | [optional] [default to False]
**company_name** | **str** |  | [optional] 
**company_vat_id** | **str** |  | [optional] 
**company_tax_exempt** | **bool** |  | [optional] [default to False]
**pp_customer_id** | **str** | ID of the corresponding customer in the payment processor | [optional] 
**trust_score** | **float** | Trust score between 0.0 and 100.0 with one decimal place | [optional] [default to 50.0]
**service_id** | **str** |  | 
**country_code** | **str** |  | [optional] 
**id** | **str** |  | 
**testmode** | **bool** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**country** | [**CountryPublic**](CountryPublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.customer_public import CustomerPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerPublic from a JSON string
customer_public_instance = CustomerPublic.from_json(json)
# print the JSON string representation of the object
print(CustomerPublic.to_json())

# convert the object into a dict
customer_public_dict = customer_public_instance.to_dict()
# create an instance of CustomerPublic from a dict
customer_public_from_dict = CustomerPublic.from_dict(customer_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


