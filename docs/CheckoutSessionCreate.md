# CheckoutSessionCreate

Schema for creating a checkout session (service-facing).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkout_mode** | [**CheckoutMode**](CheckoutMode.md) | Checkout mode (e.g. &#39;self_hosted_checkout&#39;, &#39;partner_hosted_checkout&#39;) | [optional] 
**capture_mode** | [**CaptureMode**](CaptureMode.md) | Capture mode (e.g. &#39;automatic&#39;, &#39;manual&#39;) | [optional] 
**final_redirect_url** | **str** | URL to redirect user after payment completion | [optional] 
**partner** | [**PaymentPartner**](PaymentPartner.md) | Payment Partner used when partner_hosted_checkout is used | [optional] 

## Example

```python
from tiru_pay_service_api.models.checkout_session_create import CheckoutSessionCreate

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSessionCreate from a JSON string
checkout_session_create_instance = CheckoutSessionCreate.from_json(json)
# print the JSON string representation of the object
print(CheckoutSessionCreate.to_json())

# convert the object into a dict
checkout_session_create_dict = checkout_session_create_instance.to_dict()
# create an instance of CheckoutSessionCreate from a dict
checkout_session_create_from_dict = CheckoutSessionCreate.from_dict(checkout_session_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


