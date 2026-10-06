# PaginatedResultReferralRewardProgressPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[ReferralRewardProgressPublic]**](ReferralRewardProgressPublic.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_referral_reward_progress_public import PaginatedResultReferralRewardProgressPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultReferralRewardProgressPublic from a JSON string
paginated_result_referral_reward_progress_public_instance = PaginatedResultReferralRewardProgressPublic.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultReferralRewardProgressPublic.to_json())

# convert the object into a dict
paginated_result_referral_reward_progress_public_dict = paginated_result_referral_reward_progress_public_instance.to_dict()
# create an instance of PaginatedResultReferralRewardProgressPublic from a dict
paginated_result_referral_reward_progress_public_from_dict = PaginatedResultReferralRewardProgressPublic.from_dict(paginated_result_referral_reward_progress_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


