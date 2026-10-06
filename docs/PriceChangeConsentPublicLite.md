# PriceChangeConsentPublicLite

Lite price change consents schema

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

## Example

```python
from tiru_pay_service_api.models.price_change_consent_public_lite import PriceChangeConsentPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeConsentPublicLite from a JSON string
price_change_consent_public_lite_instance = PriceChangeConsentPublicLite.from_json(json)
# print the JSON string representation of the object
print(PriceChangeConsentPublicLite.to_json())

# convert the object into a dict
price_change_consent_public_lite_dict = price_change_consent_public_lite_instance.to_dict()
# create an instance of PriceChangeConsentPublicLite from a dict
price_change_consent_public_lite_from_dict = PriceChangeConsentPublicLite.from_dict(price_change_consent_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


