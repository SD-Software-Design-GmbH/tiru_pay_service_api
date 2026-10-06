# ExpectedGrossAmount

Gross amount the paying customer confirmed. If set and the order total differs, finalizing fails with 409. Required when the order is paid by a customer other than its own.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.expected_gross_amount import ExpectedGrossAmount

# TODO update the JSON string below
json = "{}"
# create an instance of ExpectedGrossAmount from a JSON string
expected_gross_amount_instance = ExpectedGrossAmount.from_json(json)
# print the JSON string representation of the object
print(ExpectedGrossAmount.to_json())

# convert the object into a dict
expected_gross_amount_dict = expected_gross_amount_instance.to_dict()
# create an instance of ExpectedGrossAmount from a dict
expected_gross_amount_from_dict = ExpectedGrossAmount.from_dict(expected_gross_amount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


