# BalanceTopupLogPublic

Schema for returning balance topup log information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**balance_id** | **str** |  | 
**order_position_id** | **str** |  | 
**article_balance_topup_id** | **str** |  | 
**amount** | **str** |  | 
**status** | [**BalanceTopupStatus**](BalanceTopupStatus.md) |  | 
**applied_at** | **datetime** |  | 
**reverted_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.balance_topup_log_public import BalanceTopupLogPublic

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceTopupLogPublic from a JSON string
balance_topup_log_public_instance = BalanceTopupLogPublic.from_json(json)
# print the JSON string representation of the object
print(BalanceTopupLogPublic.to_json())

# convert the object into a dict
balance_topup_log_public_dict = balance_topup_log_public_instance.to_dict()
# create an instance of BalanceTopupLogPublic from a dict
balance_topup_log_public_from_dict = BalanceTopupLogPublic.from_dict(balance_topup_log_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


