# OrderApplyCodeResponse

OrderPublic plus the detected type of the code that was just applied.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**order_number** | **str** |  | 
**order_date** | **datetime** |  | 
**valid_till** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**service_id** | **str** |  | 
**order_status** | [**OrderStatus**](OrderStatus.md) |  | 
**total_amount** | **str** |  | 
**total_tax** | **str** |  | 
**total_discount** | **str** |  | 
**total_amount_after_discount** | **str** |  | 
**total_tax_after_discount** | **str** |  | 
**gross_price** | **str** | Gross after discount (total_amount_after_discount + total_tax_after_discount). | 
**gross_price_before_discount** | **str** | Gross before discount (total_amount + total_tax). | 
**credit_balance_used** | **str** |  | 
**customer_id** | **str** |  | 
**paying_customer** | [**CustomerPublicLite**](CustomerPublicLite.md) | Customer who pays this order. Equal to the customer unless someone else pays. | [optional] 
**paying_customer_anonymized** | **bool** | True when the paying customer was anonymized. paying_customer is then null. | [optional] [default to False]
**currency_code** | **str** |  | 
**applied_coupon** | [**AppliedCouponPublic**](AppliedCouponPublic.md) |  | [optional] 
**applied_referral_code** | [**AppliedReferralCodePublic**](AppliedReferralCodePublic.md) |  | [optional] 
**subscription_id** | **str** |  | [optional] 
**ext_invoice_id** | **str** |  | 
**ext_invoice_ids** | **List[Dict[str, object]]** |  | 
**invoice_number** | **str** | Number of the currently active invoice, if one was issued. | [optional] 
**order_title** | **str** |  | [optional] 
**is_trial** | **bool** |  | [optional] [default to False]
**is_free_tier** | **bool** | True when the order sells a free tier: free, no term, never invoiced. | [optional] [default to False]
**is_paid** | **bool** | True when the order is paid for: neither a trial nor a free tier. A coupon does not change that: an order discounted to 0 is still paid. | [optional] [default to True]
**trial_duration_value** | **int** |  | [optional] 
**trial_duration_unit** | [**Interval**](Interval.md) |  | [optional] 
**requires_billing_address** | **bool** | The paying customer needs an address to finalize the order. False only for a Free Tier or Trial that does not collect payment details, and then only when paid with balance in the self-hosted checkout. | [optional] [default to True]
**country_code** | **str** |  | [optional] 
**tax_country** | [**CountryPublic**](CountryPublic.md) | Country the order is taxed in: the order&#39;s country override, else the country of the customer who pays. | [optional] 
**testmode** | **bool** |  | 
**items** | [**List[OrderPositionPublicLite]**](OrderPositionPublicLite.md) |  | 
**feature_logs** | [**List[OrderFeatureLogPublic]**](OrderFeatureLogPublic.md) |  | 
**customer** | [**CustomerPublic**](CustomerPublic.md) |  | [optional] 
**next_dunning_date** | **datetime** |  | 
**due_date** | **datetime** |  | 
**features_activated_early** | **bool** |  | 
**dunning_notices** | [**List[DunningNoticePublic]**](DunningNoticePublic.md) |  | 
**payments** | [**List[PaymentPublicLite]**](PaymentPublicLite.md) |  | 
**code_type** | [**CodeType**](CodeType.md) |  | 

## Example

```python
from tiru_pay_service_api.models.order_apply_code_response import OrderApplyCodeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OrderApplyCodeResponse from a JSON string
order_apply_code_response_instance = OrderApplyCodeResponse.from_json(json)
# print the JSON string representation of the object
print(OrderApplyCodeResponse.to_json())

# convert the object into a dict
order_apply_code_response_dict = order_apply_code_response_instance.to_dict()
# create an instance of OrderApplyCodeResponse from a dict
order_apply_code_response_from_dict = OrderApplyCodeResponse.from_dict(order_apply_code_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


