# CustomerPaidStatusPublic

A customer with whether they pay, as listed and read by services and admins.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_paid_subscription** | **bool** | True while the customer pays for a running subscription that is neither in a Trial nor on a Free Tier. A subscription someone else pays for counts for the paying customer, not for this one. | [optional] [default to False]
**has_paid_order** | **bool** | True once the customer has paid for an order that is neither a Trial nor a Free Tier and kept at least part of the money: completed or partially refunded. A fully refunded, withdrawn or charged-back order does not count, nor one still waiting for its payment. | [optional] [default to False]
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
from tiru_pay_service_api.models.customer_paid_status_public import CustomerPaidStatusPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerPaidStatusPublic from a JSON string
customer_paid_status_public_instance = CustomerPaidStatusPublic.from_json(json)
# print the JSON string representation of the object
print(CustomerPaidStatusPublic.to_json())

# convert the object into a dict
customer_paid_status_public_dict = customer_paid_status_public_instance.to_dict()
# create an instance of CustomerPaidStatusPublic from a dict
customer_paid_status_public_from_dict = CustomerPaidStatusPublic.from_dict(customer_paid_status_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


