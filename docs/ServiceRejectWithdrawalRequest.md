# ServiceRejectWithdrawalRequest

Request body for service rejecting a withdrawal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rejection_reason** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.service_reject_withdrawal_request import ServiceRejectWithdrawalRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceRejectWithdrawalRequest from a JSON string
service_reject_withdrawal_request_instance = ServiceRejectWithdrawalRequest.from_json(json)
# print the JSON string representation of the object
print(ServiceRejectWithdrawalRequest.to_json())

# convert the object into a dict
service_reject_withdrawal_request_dict = service_reject_withdrawal_request_instance.to_dict()
# create an instance of ServiceRejectWithdrawalRequest from a dict
service_reject_withdrawal_request_from_dict = ServiceRejectWithdrawalRequest.from_dict(service_reject_withdrawal_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


