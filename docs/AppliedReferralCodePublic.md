# AppliedReferralCodePublic

Public representation of an applied (or queued) referral code.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**referral_code_id** | **str** |  | 
**referral_code** | [**ReferralCodePublic**](ReferralCodePublic.md) |  | [optional] 
**order_id** | **str** |  | 
**referrer_customer_id** | **str** |  | 
**referred_customer_id** | **str** |  | 
**service_id** | **str** |  | 
**applied_at** | **datetime** |  | 
**status** | [**AppliedReferralCodeStatus**](AppliedReferralCodeStatus.md) |  | 

## Example

```python
from tiru_pay_service_api.models.applied_referral_code_public import AppliedReferralCodePublic

# TODO update the JSON string below
json = "{}"
# create an instance of AppliedReferralCodePublic from a JSON string
applied_referral_code_public_instance = AppliedReferralCodePublic.from_json(json)
# print the JSON string representation of the object
print(AppliedReferralCodePublic.to_json())

# convert the object into a dict
applied_referral_code_public_dict = applied_referral_code_public_instance.to_dict()
# create an instance of AppliedReferralCodePublic from a dict
applied_referral_code_public_from_dict = AppliedReferralCodePublic.from_dict(applied_referral_code_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


