# CouponAvailabilityDeletePayload

Request payload for deleting coupon availabilities in bulk.  - `keys`: optional list of `CouponAvailabilityInput` entries describing the     exact availability rows to delete. - `delete_all`: if true, delete all availabilities for the coupon.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keys** | [**List[CouponAvailabilityInput]**](CouponAvailabilityInput.md) |  | [optional] 
**delete_all** | **bool** |  | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.coupon_availability_delete_payload import CouponAvailabilityDeletePayload

# TODO update the JSON string below
json = "{}"
# create an instance of CouponAvailabilityDeletePayload from a JSON string
coupon_availability_delete_payload_instance = CouponAvailabilityDeletePayload.from_json(json)
# print the JSON string representation of the object
print(CouponAvailabilityDeletePayload.to_json())

# convert the object into a dict
coupon_availability_delete_payload_dict = coupon_availability_delete_payload_instance.to_dict()
# create an instance of CouponAvailabilityDeletePayload from a dict
coupon_availability_delete_payload_from_dict = CouponAvailabilityDeletePayload.from_dict(coupon_availability_delete_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


