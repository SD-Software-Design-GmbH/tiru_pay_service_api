# ScheduledPriceChangePublic

Public representation of a scheduled price change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**article_availability_id** | **str** |  | [optional] 
**payg_plan_price_item_id** | **str** |  | [optional] 
**payg_plan_id** | **str** |  | [optional] 
**payg_plan_price_id** | **str** |  | [optional] 
**payg_change_field** | [**PaygChangeField**](PaygChangeField.md) |  | [optional] 
**old_price** | **str** |  | [optional] 
**old_price_gross_amount** | **str** |  | [optional] 
**new_price** | **str** |  | [optional] 
**new_price_gross_amount** | **str** |  | [optional] 
**new_currency** | **str** |  | [optional] 
**old_unit_scale** | **int** |  | [optional] 
**new_unit_scale** | **int** |  | [optional] 
**article** | [**ArticlePublicLite**](ArticlePublicLite.md) |  | [optional] 
**article_extension** | [**ArticleExtensionPublicLite**](ArticleExtensionPublicLite.md) |  | [optional] 
**article_availability** | [**ArticleAvailabilityRefPublic**](ArticleAvailabilityRefPublic.md) |  | [optional] 
**old_price_gross** | **str** |  | [optional] 
**new_price_gross** | **str** |  | [optional] 
**tax_rate** | **str** |  | [optional] 
**currency** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.scheduled_price_change_public import ScheduledPriceChangePublic

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPriceChangePublic from a JSON string
scheduled_price_change_public_instance = ScheduledPriceChangePublic.from_json(json)
# print the JSON string representation of the object
print(ScheduledPriceChangePublic.to_json())

# convert the object into a dict
scheduled_price_change_public_dict = scheduled_price_change_public_instance.to_dict()
# create an instance of ScheduledPriceChangePublic from a dict
scheduled_price_change_public_from_dict = ScheduledPriceChangePublic.from_dict(scheduled_price_change_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


