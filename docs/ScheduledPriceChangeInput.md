# ScheduledPriceChangeInput

Input for a single price change within a group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**article_availability_id** | **str** |  | [optional] 
**payg_plan_price_item_id** | **str** | Price target (price_per_unit) when payg_change_field is unset, or the item-level target for a MONTHLY_FREE_UNITS condition change when payg_change_field is set. | [optional] 
**payg_plan_id** | **str** | Plan-level condition target. Requires payg_change_field. | [optional] 
**payg_plan_price_id** | **str** | Country-level condition override target. Requires payg_change_field. | [optional] 
**payg_change_field** | [**PaygChangeField**](PaygChangeField.md) | Set to target a PAYG plan condition field instead of a price. | [optional] 
**new_price** | [**NewPrice**](NewPrice.md) |  | [optional] 
**new_price_gross_amount** | [**NewPriceGrossAmount**](NewPriceGrossAmount.md) |  | [optional] 
**new_price_net_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | The new net price tier table. Only valid for article_id/article_extension_id/article_availability_id targets. | [optional] 
**new_price_gross_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | The new gross price tier table. Only valid for article_id/article_extension_id/article_availability_id targets. | [optional] 
**new_price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How the new tiers are billed: graduated (default) or volume. Ignored for a flat price. | [optional] 
**new_currency** | **str** | Only valid together with article_availability_id. Lets an availability that currently inherits the base currency switch to its own ISO 4217 currency. | [optional] 
**new_unit_scale** | **int** | The new unit_scale. Required for payg_change_field&#x3D;UNIT_SCALE, not used otherwise. | [optional] 

## Example

```python
from tiru_pay_service_api.models.scheduled_price_change_input import ScheduledPriceChangeInput

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPriceChangeInput from a JSON string
scheduled_price_change_input_instance = ScheduledPriceChangeInput.from_json(json)
# print the JSON string representation of the object
print(ScheduledPriceChangeInput.to_json())

# convert the object into a dict
scheduled_price_change_input_dict = scheduled_price_change_input_instance.to_dict()
# create an instance of ScheduledPriceChangeInput from a dict
scheduled_price_change_input_from_dict = ScheduledPriceChangeInput.from_dict(scheduled_price_change_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


