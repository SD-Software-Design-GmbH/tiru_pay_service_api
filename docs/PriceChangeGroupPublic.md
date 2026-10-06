# PriceChangeGroupPublic

Public representation of a price change group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**effective_date** | **datetime** |  | [optional] 
**effective_date_new_customers** | **datetime** |  | 
**policy** | [**PriceChangePolicy**](PriceChangePolicy.md) |  | 
**status** | [**PriceChangeGroupStatus**](PriceChangeGroupStatus.md) |  | 
**service_id** | **str** |  | 
**created_at** | **datetime** |  | 
**changes** | [**List[ScheduledPriceChangePublic]**](ScheduledPriceChangePublic.md) |  | [optional] 
**consents** | [**List[PriceChangeConsentPublicLite]**](PriceChangeConsentPublicLite.md) |  | [optional] 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.price_change_group_public import PriceChangeGroupPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeGroupPublic from a JSON string
price_change_group_public_instance = PriceChangeGroupPublic.from_json(json)
# print the JSON string representation of the object
print(PriceChangeGroupPublic.to_json())

# convert the object into a dict
price_change_group_public_dict = price_change_group_public_instance.to_dict()
# create an instance of PriceChangeGroupPublic from a dict
price_change_group_public_from_dict = PriceChangeGroupPublic.from_dict(price_change_group_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


