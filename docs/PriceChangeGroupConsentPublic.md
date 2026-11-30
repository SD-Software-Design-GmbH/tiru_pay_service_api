# PriceChangeGroupConsentPublic

A consent of a price change group with the customer who decides.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**price_change_group_id** | **str** |  | 
**customer_id** | **str** |  | 
**status** | [**PriceChangeConsentStatus**](PriceChangeConsentStatus.md) |  | 
**responded_at** | **datetime** |  | [optional] 
**consented_by_user_id** | **str** |  | [optional] 
**testmode** | **bool** |  | 
**customer** | [**CustomerPublic**](CustomerPublic.md) |  | 
**affected_subscriptions** | **int** | Subscriptions of this customer the group changes: those they pay for and their PAYG ones. | [optional] [default to 0]

## Example

```python
from tiru_pay_service_api.models.price_change_group_consent_public import PriceChangeGroupConsentPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeGroupConsentPublic from a JSON string
price_change_group_consent_public_instance = PriceChangeGroupConsentPublic.from_json(json)
# print the JSON string representation of the object
print(PriceChangeGroupConsentPublic.to_json())

# convert the object into a dict
price_change_group_consent_public_dict = price_change_group_consent_public_instance.to_dict()
# create an instance of PriceChangeGroupConsentPublic from a dict
price_change_group_consent_public_from_dict = PriceChangeGroupConsentPublic.from_dict(price_change_group_consent_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


