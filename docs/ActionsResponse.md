# ActionsResponse

Aggregated response containing all action items for a customer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[ActionItem]**](ActionItem.md) |  | 
**total_count** | **int** |  | 
**counts_by_severity** | **Dict[str, int]** |  | 

## Example

```python
from tiru_pay_service_api.models.actions_response import ActionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ActionsResponse from a JSON string
actions_response_instance = ActionsResponse.from_json(json)
# print the JSON string representation of the object
print(ActionsResponse.to_json())

# convert the object into a dict
actions_response_dict = actions_response_instance.to_dict()
# create an instance of ActionsResponse from a dict
actions_response_from_dict = ActionsResponse.from_dict(actions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


