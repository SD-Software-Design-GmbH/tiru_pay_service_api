# ReferralCodePublic

Public representation of a customer's referral code.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**service_id** | **str** |  | 
**is_active** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.referral_code_public import ReferralCodePublic

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralCodePublic from a JSON string
referral_code_public_instance = ReferralCodePublic.from_json(json)
# print the JSON string representation of the object
print(ReferralCodePublic.to_json())

# convert the object into a dict
referral_code_public_dict = referral_code_public_instance.to_dict()
# create an instance of ReferralCodePublic from a dict
referral_code_public_from_dict = ReferralCodePublic.from_dict(referral_code_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


