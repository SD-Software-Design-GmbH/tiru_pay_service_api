# ReferralPolicyUpdate

Schema for updating a service's referral policy, including its tier ladder.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_active** | **bool** |  | [optional] 
**payout_delay_days** | **int** |  | [optional] 
**convert_referrer_reward** | **bool** |  | [optional] 
**first_order_only** | **bool** |  | [optional] 
**tiers** | [**List[ReferralRewardTierInput]**](ReferralRewardTierInput.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.referral_policy_update import ReferralPolicyUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralPolicyUpdate from a JSON string
referral_policy_update_instance = ReferralPolicyUpdate.from_json(json)
# print the JSON string representation of the object
print(ReferralPolicyUpdate.to_json())

# convert the object into a dict
referral_policy_update_dict = referral_policy_update_instance.to_dict()
# create an instance of ReferralPolicyUpdate from a dict
referral_policy_update_from_dict = ReferralPolicyUpdate.from_dict(referral_policy_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


