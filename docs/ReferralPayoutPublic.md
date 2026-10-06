# ReferralPayoutPublic

Public representation of a referral payout.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**referral_reward_tier_id** | **str** |  | 
**beneficiary** | [**ReferralPayoutBeneficiary**](ReferralPayoutBeneficiary.md) |  | 
**beneficiary_customer_id** | **str** |  | 
**status** | [**ReferralPayoutStatus**](ReferralPayoutStatus.md) |  | 
**threshold_crossed_at** | **datetime** |  | 
**due_at** | **datetime** |  | 
**reward_amount_at_creation** | **str** |  | 
**reward_currency_code_at_creation** | **str** |  | 
**paid_amount** | **str** |  | [optional] 
**paid_currency_code** | **str** |  | [optional] 
**credit_transaction_id** | **str** |  | [optional] 
**cancelled_reason** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.referral_payout_public import ReferralPayoutPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ReferralPayoutPublic from a JSON string
referral_payout_public_instance = ReferralPayoutPublic.from_json(json)
# print the JSON string representation of the object
print(ReferralPayoutPublic.to_json())

# convert the object into a dict
referral_payout_public_dict = referral_payout_public_instance.to_dict()
# create an instance of ReferralPayoutPublic from a dict
referral_payout_public_from_dict = ReferralPayoutPublic.from_dict(referral_payout_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


