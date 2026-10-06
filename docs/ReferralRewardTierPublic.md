# ReferralRewardTierPublic

Public representation of a reward tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**tier_order** | **int** |  | 
**referrer_reward_amount** | **str** |  | 
**referrer_reward_currency_code** | **str** |  | 
**thresholds** | [**List[ReferralTierThresholdPublic]**](ReferralTierThresholdPublic.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.referral_reward_tier_public import ReferralRewardTierPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralRewardTierPublic from a JSON string
referral_reward_tier_public_instance = ReferralRewardTierPublic.from_json(json)
# print the JSON string representation of the object
print(ReferralRewardTierPublic.to_json())

# convert the object into a dict
referral_reward_tier_public_dict = referral_reward_tier_public_instance.to_dict()
# create an instance of ReferralRewardTierPublic from a dict
referral_reward_tier_public_from_dict = ReferralRewardTierPublic.from_dict(referral_reward_tier_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


