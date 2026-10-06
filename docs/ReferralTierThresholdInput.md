# ReferralTierThresholdInput

Input for a single per-currency threshold within a tier upsert.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | 
**cumulative_spend_threshold** | [**CumulativeSpendThreshold**](CumulativeSpendThreshold.md) |  | 
**referee_reward_amount** | [**RefereeRewardAmount**](RefereeRewardAmount.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.referral_tier_threshold_input import ReferralTierThresholdInput

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralTierThresholdInput from a JSON string
referral_tier_threshold_input_instance = ReferralTierThresholdInput.from_json(json)
# print the JSON string representation of the object
print(ReferralTierThresholdInput.to_json())

# convert the object into a dict
referral_tier_threshold_input_dict = referral_tier_threshold_input_instance.to_dict()
# create an instance of ReferralTierThresholdInput from a dict
referral_tier_threshold_input_from_dict = ReferralTierThresholdInput.from_dict(referral_tier_threshold_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


