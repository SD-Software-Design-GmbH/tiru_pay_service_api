# PriceChangeConsentSubmit

Schema for submitting a consent response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**price_change_group_id** | **str** |  | 
**accepted** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.price_change_consent_submit import PriceChangeConsentSubmit

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeConsentSubmit from a JSON string
price_change_consent_submit_instance = PriceChangeConsentSubmit.from_json(json)
# print the JSON string representation of the object
print(PriceChangeConsentSubmit.to_json())

# convert the object into a dict
price_change_consent_submit_dict = price_change_consent_submit_instance.to_dict()
# create an instance of PriceChangeConsentSubmit from a dict
price_change_consent_submit_from_dict = PriceChangeConsentSubmit.from_dict(price_change_consent_submit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


