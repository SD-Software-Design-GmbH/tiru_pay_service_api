# CreditBalancePublic

Full schema for returning credit balance information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**customer_id** | **str** |  | 
**service_id** | **str** |  | 
**currency_code** | **str** |  | 
**current_balance** | **str** |  | 
**status** | [**BalanceStatus**](BalanceStatus.md) |  | 
**testmode** | **bool** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.credit_balance_public import CreditBalancePublic

# TODO update the JSON string below
json = "{}"
# create an instance of CreditBalancePublic from a JSON string
credit_balance_public_instance = CreditBalancePublic.from_json(json)
# print the JSON string representation of the object
print(CreditBalancePublic.to_json())

# convert the object into a dict
credit_balance_public_dict = credit_balance_public_instance.to_dict()
# create an instance of CreditBalancePublic from a dict
credit_balance_public_from_dict = CreditBalancePublic.from_dict(credit_balance_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


