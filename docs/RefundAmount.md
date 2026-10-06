# RefundAmount

Gross refund amount to process. If None, the full remaining order amount is used. Only relevant when execute_refund=True.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.refund_amount import RefundAmount

# TODO update the JSON string below
json = "{}"
# create an instance of RefundAmount from a JSON string
refund_amount_instance = RefundAmount.from_json(json)
# print the JSON string representation of the object
print(RefundAmount.to_json())

# convert the object into a dict
refund_amount_dict = refund_amount_instance.to_dict()
# create an instance of RefundAmount from a dict
refund_amount_from_dict = RefundAmount.from_dict(refund_amount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


