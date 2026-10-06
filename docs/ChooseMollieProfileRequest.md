# ChooseMollieProfileRequest

Request schema for choosing a Mollie profile. The mollie_profile_id is required.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mollie_profile_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.choose_mollie_profile_request import ChooseMollieProfileRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChooseMollieProfileRequest from a JSON string
choose_mollie_profile_request_instance = ChooseMollieProfileRequest.from_json(json)
# print the JSON string representation of the object
print(ChooseMollieProfileRequest.to_json())

# convert the object into a dict
choose_mollie_profile_request_dict = choose_mollie_profile_request_instance.to_dict()
# create an instance of ChooseMollieProfileRequest from a dict
choose_mollie_profile_request_from_dict = ChooseMollieProfileRequest.from_dict(choose_mollie_profile_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


