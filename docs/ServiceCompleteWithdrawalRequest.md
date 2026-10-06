# ServiceCompleteWithdrawalRequest

Request body for service manually completing a NOTIFY-mode withdrawal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**execute_refund** | **bool** | If False, TiruPay skips refund execution. Use when the refund was processed externally. | [optional] [default to True]
**refund_amount** | [**RefundAmount**](RefundAmount.md) |  | [optional] 
**external_refund_id** | **str** | External refund ID to record. Optional regardless of execute_refund. | [optional] 

## Example

```python
from tiru_pay_service_api.models.service_complete_withdrawal_request import ServiceCompleteWithdrawalRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceCompleteWithdrawalRequest from a JSON string
service_complete_withdrawal_request_instance = ServiceCompleteWithdrawalRequest.from_json(json)
# print the JSON string representation of the object
print(ServiceCompleteWithdrawalRequest.to_json())

# convert the object into a dict
service_complete_withdrawal_request_dict = service_complete_withdrawal_request_instance.to_dict()
# create an instance of ServiceCompleteWithdrawalRequest from a dict
service_complete_withdrawal_request_from_dict = ServiceCompleteWithdrawalRequest.from_dict(service_complete_withdrawal_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


