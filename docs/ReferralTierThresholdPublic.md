# ReferralTierThresholdPublic

Public representation of a per-currency tier threshold.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**currency_code** | **str** |  | 
**cumulative_spend_threshold** | **str** |  | 
**referee_reward_amount** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.referral_tier_threshold_public import ReferralTierThresholdPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralTierThresholdPublic from a JSON string
referral_tier_threshold_public_instance = ReferralTierThresholdPublic.from_json(json)
# print the JSON string representation of the object
print(ReferralTierThresholdPublic.to_json())

# convert the object into a dict
referral_tier_threshold_public_dict = referral_tier_threshold_public_instance.to_dict()
# create an instance of ReferralTierThresholdPublic from a dict
referral_tier_threshold_public_from_dict = ReferralTierThresholdPublic.from_dict(referral_tier_threshold_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


