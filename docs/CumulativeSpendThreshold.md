# CumulativeSpendThreshold

0 means the tier is crossed by the redemption alone, with no minimum spend.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.cumulative_spend_threshold import CumulativeSpendThreshold

# TODO update the JSON string below
json = "{}"
# create an instance of CumulativeSpendThreshold from a JSON string
cumulative_spend_threshold_instance = CumulativeSpendThreshold.from_json(json)
# print the JSON string representation of the object
print(CumulativeSpendThreshold.to_json())

# convert the object into a dict
cumulative_spend_threshold_dict = cumulative_spend_threshold_instance.to_dict()
# create an instance of CumulativeSpendThreshold from a dict
cumulative_spend_threshold_from_dict = CumulativeSpendThreshold.from_dict(cumulative_spend_threshold_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


