# ReferralRewardProgressPublic

Public representation of a winning referral redemption.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**applied_referral_code_id** | **str** |  | 
**service_id** | **str** |  | 
**referred_customer_id** | **str** |  | 
**created_at** | **datetime** |  | 
**payouts** | [**List[ReferralPayoutPublic]**](ReferralPayoutPublic.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.referral_reward_progress_public import ReferralRewardProgressPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralRewardProgressPublic from a JSON string
referral_reward_progress_public_instance = ReferralRewardProgressPublic.from_json(json)
# print the JSON string representation of the object
print(ReferralRewardProgressPublic.to_json())

# convert the object into a dict
referral_reward_progress_public_dict = referral_reward_progress_public_instance.to_dict()
# create an instance of ReferralRewardProgressPublic from a dict
referral_reward_progress_public_from_dict = ReferralRewardProgressPublic.from_dict(referral_reward_progress_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


