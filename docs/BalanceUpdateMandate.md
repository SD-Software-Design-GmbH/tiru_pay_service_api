# BalanceUpdateMandate

Schema for linking a mandate to a PAYG balance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mandate_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.balance_update_mandate import BalanceUpdateMandate

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceUpdateMandate from a JSON string
balance_update_mandate_instance = BalanceUpdateMandate.from_json(json)
# print the JSON string representation of the object
print(BalanceUpdateMandate.to_json())

# convert the object into a dict
balance_update_mandate_dict = balance_update_mandate_instance.to_dict()
# create an instance of BalanceUpdateMandate from a dict
balance_update_mandate_from_dict = BalanceUpdateMandate.from_dict(balance_update_mandate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


