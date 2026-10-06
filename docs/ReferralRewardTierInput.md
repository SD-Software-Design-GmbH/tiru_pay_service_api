# ReferralRewardTierInput

Input for a single reward tier within a policy create/update.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier_order** | **int** |  | 
**referrer_reward_amount** | [**ReferrerRewardAmount**](ReferrerRewardAmount.md) |  | 
**referrer_reward_currency_code** | **str** |  | 
**thresholds** | [**List[ReferralTierThresholdInput]**](ReferralTierThresholdInput.md) |  | 

## Example

```python
from tiru_pay_service_api.models.referral_reward_tier_input import ReferralRewardTierInput

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralRewardTierInput from a JSON string
referral_reward_tier_input_instance = ReferralRewardTierInput.from_json(json)
# print the JSON string representation of the object
print(ReferralRewardTierInput.to_json())

# convert the object into a dict
referral_reward_tier_input_dict = referral_reward_tier_input_instance.to_dict()
# create an instance of ReferralRewardTierInput from a dict
referral_reward_tier_input_from_dict = ReferralRewardTierInput.from_dict(referral_reward_tier_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


