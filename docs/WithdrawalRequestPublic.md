# WithdrawalRequestPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**order_id** | **str** |  | 
**withdrawal_config_id** | **str** |  | 
**submitted_at** | **datetime** |  | 
**deadline_at** | **datetime** |  | 
**is_authenticated** | **bool** |  | 
**status** | [**WithdrawalStatus**](WithdrawalStatus.md) |  | 
**rejection_reason** | **str** |  | 
**processed_at** | **datetime** |  | 
**processed_by_user_id** | **str** |  | 
**order_refund_id** | **str** |  | 
**external_refund_id** | **str** |  | 
**created_at** | **datetime** |  | 
**testmode** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.withdrawal_request_public import WithdrawalRequestPublic

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawalRequestPublic from a JSON string
withdrawal_request_public_instance = WithdrawalRequestPublic.from_json(json)
# print the JSON string representation of the object
print(WithdrawalRequestPublic.to_json())

# convert the object into a dict
withdrawal_request_public_dict = withdrawal_request_public_instance.to_dict()
# create an instance of WithdrawalRequestPublic from a dict
withdrawal_request_public_from_dict = WithdrawalRequestPublic.from_dict(withdrawal_request_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


