# DunningTierFeeInput

Input for a single currency's fee within a tier upsert.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | 
**fee_amount** | [**FeeAmount**](FeeAmount.md) |  | 

## Example

```python
from tiru_pay_service_api.models.dunning_tier_fee_input import DunningTierFeeInput

# TODO update the JSON string below
json = "{}"
# create an instance of DunningTierFeeInput from a JSON string
dunning_tier_fee_input_instance = DunningTierFeeInput.from_json(json)
# print the JSON string representation of the object
print(DunningTierFeeInput.to_json())

# convert the object into a dict
dunning_tier_fee_input_dict = dunning_tier_fee_input_instance.to_dict()
# create an instance of DunningTierFeeInput from a dict
dunning_tier_fee_input_from_dict = DunningTierFeeInput.from_dict(dunning_tier_fee_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


