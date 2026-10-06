# PaygPlanPricePaymentMethodPublic

Schema for returning a PaygPlanPricePaymentMethod.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**payg_plan_price_id** | **str** |  | 
**payment_method_id** | **str** |  | 
**is_enabled** | **bool** |  | 
**created_at** | **datetime** |  | 
**payment_method** | [**PaymentMethodPublicLite**](PaymentMethodPublicLite.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.payg_plan_price_payment_method_public import PaygPlanPricePaymentMethodPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaygPlanPricePaymentMethodPublic from a JSON string
payg_plan_price_payment_method_public_instance = PaygPlanPricePaymentMethodPublic.from_json(json)
# print the JSON string representation of the object
print(PaygPlanPricePaymentMethodPublic.to_json())

# convert the object into a dict
payg_plan_price_payment_method_public_dict = payg_plan_price_payment_method_public_instance.to_dict()
# create an instance of PaygPlanPricePaymentMethodPublic from a dict
payg_plan_price_payment_method_public_from_dict = PaygPlanPricePaymentMethodPublic.from_dict(payg_plan_price_payment_method_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


