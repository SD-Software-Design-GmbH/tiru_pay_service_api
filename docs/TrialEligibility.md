# TrialEligibility

Whether a customer can start a Trial of an article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eligible** | **bool** |  | 
**reason** | [**TrialIneligibilityReason**](TrialIneligibilityReason.md) | Why not: not_offered (the article offers no Trial), fallback_unavailable (the Free Tier the Trial falls back to is not offered in the customer&#39;s country), has_paid_subscription (the customer already holds a paid plan of the category) or already_used (the one Trial of the category is used up). None if eligible. | [optional] 

## Example

```python
from tiru_pay_service_api.models.trial_eligibility import TrialEligibility

# TODO update the JSON string below
json = "{}"
# create an instance of TrialEligibility from a JSON string
trial_eligibility_instance = TrialEligibility.from_json(json)
# print the JSON string representation of the object
print(TrialEligibility.to_json())

# convert the object into a dict
trial_eligibility_dict = trial_eligibility_instance.to_dict()
# create an instance of TrialEligibility from a dict
trial_eligibility_from_dict = TrialEligibility.from_dict(trial_eligibility_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


