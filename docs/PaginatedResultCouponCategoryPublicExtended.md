# PaginatedResultCouponCategoryPublicExtended


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[CouponCategoryPublicExtended]**](CouponCategoryPublicExtended.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_coupon_category_public_extended import PaginatedResultCouponCategoryPublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultCouponCategoryPublicExtended from a JSON string
paginated_result_coupon_category_public_extended_instance = PaginatedResultCouponCategoryPublicExtended.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultCouponCategoryPublicExtended.to_json())

# convert the object into a dict
paginated_result_coupon_category_public_extended_dict = paginated_result_coupon_category_public_extended_instance.to_dict()
# create an instance of PaginatedResultCouponCategoryPublicExtended from a dict
paginated_result_coupon_category_public_extended_from_dict = PaginatedResultCouponCategoryPublicExtended.from_dict(paginated_result_coupon_category_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


