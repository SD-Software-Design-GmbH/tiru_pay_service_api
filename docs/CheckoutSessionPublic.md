# CheckoutSessionPublic

Schema returned after creating a checkout session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**session_id** | **str** | The checkout session ID | 
**order_id** | **str** | The order ID this session is for | 
**checkout_url** | **str** | Full URL to redirect the user to for checkout | 

## Example

```python
from tiru_pay_service_api.models.checkout_session_public import CheckoutSessionPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSessionPublic from a JSON string
checkout_session_public_instance = CheckoutSessionPublic.from_json(json)
# print the JSON string representation of the object
print(CheckoutSessionPublic.to_json())

# convert the object into a dict
checkout_session_public_dict = checkout_session_public_instance.to_dict()
# create an instance of CheckoutSessionPublic from a dict
checkout_session_public_from_dict = CheckoutSessionPublic.from_dict(checkout_session_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


