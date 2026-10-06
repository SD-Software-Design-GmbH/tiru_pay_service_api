# CustomerUpdate

The CustomerUpdate schema which is used to update an existing customer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**street** | **str** |  | [optional] 
**city** | **str** |  | [optional] 
**postal_code** | **str** |  | [optional] 
**country_code** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**is_company** | **bool** |  | [optional] 
**company_name** | **str** |  | [optional] 
**company_vat_id** | **str** |  | [optional] 
**company_tax_exempt** | **bool** |  | [optional] 
**ext_invoicing_id** | **str** |  | [optional] 
**locale** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.customer_update import CustomerUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerUpdate from a JSON string
customer_update_instance = CustomerUpdate.from_json(json)
# print the JSON string representation of the object
print(CustomerUpdate.to_json())

# convert the object into a dict
customer_update_dict = customer_update_instance.to_dict()
# create an instance of CustomerUpdate from a dict
customer_update_from_dict = CustomerUpdate.from_dict(customer_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


