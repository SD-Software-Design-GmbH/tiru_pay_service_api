# TerminationRightInfo

Customer-facing view of a special termination right.  Defined here (instead of reusing SpecialTerminationRightPublic) to avoid an import cycle: special_termination_right_models imports this module.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**country_code** | **str** |  | [optional] 
**valid_from** | **datetime** |  | 
**valid_until** | **datetime** |  | 
**cancellation_effective_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.termination_right_info import TerminationRightInfo

# TODO update the JSON string below
json = "{}"
# create an instance of TerminationRightInfo from a JSON string
termination_right_info_instance = TerminationRightInfo.from_json(json)
# print the JSON string representation of the object
print(TerminationRightInfo.to_json())

# convert the object into a dict
termination_right_info_dict = termination_right_info_instance.to_dict()
# create an instance of TerminationRightInfo from a dict
termination_right_info_from_dict = TerminationRightInfo.from_dict(termination_right_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


