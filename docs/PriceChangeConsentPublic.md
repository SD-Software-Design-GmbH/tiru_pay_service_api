# PriceChangeConsentPublic

Public representation of a price change consent.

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
**group** | [**PriceChangeGroupPublic**](PriceChangeGroupPublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.price_change_consent_public import PriceChangeConsentPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeConsentPublic from a JSON string
price_change_consent_public_instance = PriceChangeConsentPublic.from_json(json)
# print the JSON string representation of the object
print(PriceChangeConsentPublic.to_json())

# convert the object into a dict
price_change_consent_public_dict = price_change_consent_public_instance.to_dict()
# create an instance of PriceChangeConsentPublic from a dict
price_change_consent_public_from_dict = PriceChangeConsentPublic.from_dict(price_change_consent_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


