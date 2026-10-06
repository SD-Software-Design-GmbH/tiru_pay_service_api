# CreditTransactionPublic

Full schema for returning credit transaction information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**transaction_type** | [**CreditTransactionType**](CreditTransactionType.md) |  | 
**amount** | **str** |  | 
**balance_after** | **str** |  | 
**created_at** | **datetime** |  | 
**credit_balance_id** | **str** |  | 
**balance_before** | **str** |  | 
**description** | **str** |  | 
**reference_type** | [**CreditTransactionReferenceType**](CreditTransactionReferenceType.md) |  | 
**reference_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.credit_transaction_public import CreditTransactionPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CreditTransactionPublic from a JSON string
credit_transaction_public_instance = CreditTransactionPublic.from_json(json)
# print the JSON string representation of the object
print(CreditTransactionPublic.to_json())

# convert the object into a dict
credit_transaction_public_dict = credit_transaction_public_instance.to_dict()
# create an instance of CreditTransactionPublic from a dict
credit_transaction_public_from_dict = CreditTransactionPublic.from_dict(credit_transaction_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


