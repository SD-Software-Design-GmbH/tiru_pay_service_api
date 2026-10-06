# ReferralPolicyPublic

Public representation of a referral policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**service_id** | **str** |  | 
**is_active** | **bool** |  | 
**payout_delay_days** | **int** |  | 
**convert_referrer_reward** | **bool** |  | 
**first_order_only** | **bool** |  | 
**tiers** | [**List[ReferralRewardTierPublic]**](ReferralRewardTierPublic.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.referral_policy_public import ReferralPolicyPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralPolicyPublic from a JSON string
referral_policy_public_instance = ReferralPolicyPublic.from_json(json)
# print the JSON string representation of the object
print(ReferralPolicyPublic.to_json())

# convert the object into a dict
referral_policy_public_dict = referral_policy_public_instance.to_dict()
# create an instance of ReferralPolicyPublic from a dict
referral_policy_public_from_dict = ReferralPolicyPublic.from_dict(referral_policy_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


