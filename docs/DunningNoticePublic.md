# DunningNoticePublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**order_id** | **str** |  | 
**round_number** | **int** |  | 
**dunning_tier_id** | **str** |  | 
**previous_notice_id** | **str** |  | 
**fee_position_id** | **str** |  | 
**ext_invoice_id** | **str** |  | 
**reminder_deadline** | **datetime** |  | 
**sent_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.dunning_notice_public import DunningNoticePublic

# TODO update the JSON string below
json = "{}"
# create an instance of DunningNoticePublic from a JSON string
dunning_notice_public_instance = DunningNoticePublic.from_json(json)
# print the JSON string representation of the object
print(DunningNoticePublic.to_json())

# convert the object into a dict
dunning_notice_public_dict = dunning_notice_public_instance.to_dict()
# create an instance of DunningNoticePublic from a dict
dunning_notice_public_from_dict = DunningNoticePublic.from_dict(dunning_notice_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


