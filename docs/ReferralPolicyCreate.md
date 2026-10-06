# ReferralPolicyCreate

Schema for creating a service's referral policy, including its initial tier ladder.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_active** | **bool** |  | [optional] [default to False]
**payout_delay_days** | **int** |  | [optional] 
**convert_referrer_reward** | **bool** |  | [optional] [default to False]
**first_order_only** | **bool** |  | [optional] [default to False]
**tiers** | [**List[ReferralRewardTierInput]**](ReferralRewardTierInput.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.referral_policy_create import ReferralPolicyCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralPolicyCreate from a JSON string
referral_policy_create_instance = ReferralPolicyCreate.from_json(json)
# print the JSON string representation of the object
print(ReferralPolicyCreate.to_json())

# convert the object into a dict
referral_policy_create_dict = referral_policy_create_instance.to_dict()
# create an instance of ReferralPolicyCreate from a dict
referral_policy_create_from_dict = ReferralPolicyCreate.from_dict(referral_policy_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


