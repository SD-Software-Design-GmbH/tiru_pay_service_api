# tiru_pay_service_api.CouponsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_category_availabilities_service**](CouponsApi.md#add_category_availabilities_service) | **POST** /coupons/categories/{category_id}/availabilities | Add Availabilities To Category
[**create_coupon_category_service**](CouponsApi.md#create_coupon_category_service) | **POST** /coupons/categories | Create Coupon Category
[**create_coupon_service**](CouponsApi.md#create_coupon_service) | **POST** /coupons/ | Create Coupon
[**delete_category_availabilities_service**](CouponsApi.md#delete_category_availabilities_service) | **DELETE** /coupons/categories/{category_id}/availabilities | Remove Availabilities From Category
[**delete_coupon_category_service**](CouponsApi.md#delete_coupon_category_service) | **DELETE** /coupons/categories/{category_id} | Delete Coupon Category
[**delete_coupon_service**](CouponsApi.md#delete_coupon_service) | **DELETE** /coupons/{coupon_id} | Delete Coupon
[**get_applied_coupons_service**](CouponsApi.md#get_applied_coupons_service) | **GET** /coupons/{coupon_id}/applied | Get Applied Coupons
[**get_coupon_category_availabilities_service**](CouponsApi.md#get_coupon_category_availabilities_service) | **GET** /coupons/categories/{category_id}/availabilities | Get Coupon Category Availabilities
[**get_coupon_category_service**](CouponsApi.md#get_coupon_category_service) | **GET** /coupons/categories/{category_id} | Get Coupon Category
[**get_coupon_service**](CouponsApi.md#get_coupon_service) | **GET** /coupons/{coupon_id} | Get Coupon By Id
[**get_coupons_service**](CouponsApi.md#get_coupons_service) | **GET** /coupons/ | Get Coupons
[**list_coupon_categories_service**](CouponsApi.md#list_coupon_categories_service) | **GET** /coupons/categories | List Coupon Categories
[**update_coupon_category_service**](CouponsApi.md#update_coupon_category_service) | **PATCH** /coupons/categories/{category_id} | Update Coupon Category
[**update_coupon_service**](CouponsApi.md#update_coupon_service) | **PATCH** /coupons/{coupon_id} | Update Coupon
[**validate_coupon_service**](CouponsApi.md#validate_coupon_service) | **POST** /coupons/{coupon_id}/validate | Validate Coupon


# **add_category_availabilities_service**
> object add_category_availabilities_service(category_id, coupon_availability_input)

Add Availabilities To Category

Bulk-add availabilities to a coupon category. Existing availabilities are skipped.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_availability_input import CouponAvailabilityInput
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    category_id = 'category_id_example' # str | 
    coupon_availability_input = [tiru_pay_service_api.CouponAvailabilityInput()] # List[CouponAvailabilityInput] | 

    try:
        # Add Availabilities To Category
        api_response = api_instance.add_category_availabilities_service(category_id, coupon_availability_input)
        print("The response of CouponsApi->add_category_availabilities_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->add_category_availabilities_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 
 **coupon_availability_input** | [**List[CouponAvailabilityInput]**](CouponAvailabilityInput.md)|  | 

### Return type

**object**

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_coupon_category_service**
> CouponCategoryPublic create_coupon_category_service(coupon_category_create)

Create Coupon Category

Create a new coupon category.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_category_create import CouponCategoryCreate
from tiru_pay_service_api.models.coupon_category_public import CouponCategoryPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    coupon_category_create = tiru_pay_service_api.CouponCategoryCreate() # CouponCategoryCreate | 

    try:
        # Create Coupon Category
        api_response = api_instance.create_coupon_category_service(coupon_category_create)
        print("The response of CouponsApi->create_coupon_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->create_coupon_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_category_create** | [**CouponCategoryCreate**](CouponCategoryCreate.md)|  | 

### Return type

[**CouponCategoryPublic**](CouponCategoryPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_coupon_service**
> CouponPublic create_coupon_service(coupon_create)

Create Coupon

Create a new coupon.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_create import CouponCreate
from tiru_pay_service_api.models.coupon_public import CouponPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    coupon_create = tiru_pay_service_api.CouponCreate() # CouponCreate | 

    try:
        # Create Coupon
        api_response = api_instance.create_coupon_service(coupon_create)
        print("The response of CouponsApi->create_coupon_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->create_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_create** | [**CouponCreate**](CouponCreate.md)|  | 

### Return type

[**CouponPublic**](CouponPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_category_availabilities_service**
> delete_category_availabilities_service(category_id, coupon_availability_delete_payload)

Remove Availabilities From Category

Bulk-delete availabilities from a category. Provide `keys` to delete specific rows, or set `delete_all`.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_availability_delete_payload import CouponAvailabilityDeletePayload
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    category_id = 'category_id_example' # str | 
    coupon_availability_delete_payload = tiru_pay_service_api.CouponAvailabilityDeletePayload() # CouponAvailabilityDeletePayload | 

    try:
        # Remove Availabilities From Category
        api_instance.delete_category_availabilities_service(category_id, coupon_availability_delete_payload)
    except Exception as e:
        print("Exception when calling CouponsApi->delete_category_availabilities_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 
 **coupon_availability_delete_payload** | [**CouponAvailabilityDeletePayload**](CouponAvailabilityDeletePayload.md)|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_coupon_category_service**
> delete_coupon_category_service(category_id)

Delete Coupon Category

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    category_id = 'category_id_example' # str | 

    try:
        # Delete Coupon Category
        api_instance.delete_coupon_category_service(category_id)
    except Exception as e:
        print("Exception when calling CouponsApi->delete_coupon_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_coupon_service**
> delete_coupon_service(coupon_id)

Delete Coupon

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    coupon_id = 'coupon_id_example' # str | 

    try:
        # Delete Coupon
        api_instance.delete_coupon_service(coupon_id)
    except Exception as e:
        print("Exception when calling CouponsApi->delete_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_applied_coupons_service**
> PaginatedResultAppliedCouponPublic get_applied_coupons_service(coupon_id, offset=offset, limit=limit)

Get Applied Coupons

Return paginated list of AppliedCoupon rows for a coupon (admin/service scoped).

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_applied_coupon_public import PaginatedResultAppliedCouponPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    coupon_id = 'coupon_id_example' # str | 
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Applied Coupons
        api_response = api_instance.get_applied_coupons_service(coupon_id, offset=offset, limit=limit)
        print("The response of CouponsApi->get_applied_coupons_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->get_applied_coupons_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_id** | **str**|  | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultAppliedCouponPublic**](PaginatedResultAppliedCouponPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coupon_category_availabilities_service**
> PaginatedResultCouponAvailabilityPublic get_coupon_category_availabilities_service(category_id, search=search, offset=offset, limit=limit)

Get Coupon Category Availabilities

Fetches the availabilities of this coupon category, paginated.

Args:
    category_id: The id of the category
    session: Database session
    principal: Current logged in principal
    scope_service_ids: Service ids the principal has access to
    search: Search string over the target names
    offset: Pagination offset
    limit: Pagination limit

Returns:
    PaginatedResult of availabilities.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_coupon_availability_public import PaginatedResultCouponAvailabilityPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    category_id = 'category_id_example' # str | 
    search = 'search_example' # str | Search by the name of the article, extension or article category (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Coupon Category Availabilities
        api_response = api_instance.get_coupon_category_availabilities_service(category_id, search=search, offset=offset, limit=limit)
        print("The response of CouponsApi->get_coupon_category_availabilities_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->get_coupon_category_availabilities_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 
 **search** | **str**| Search by the name of the article, extension or article category | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCouponAvailabilityPublic**](PaginatedResultCouponAvailabilityPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coupon_category_service**
> CouponCategoryPublic get_coupon_category_service(category_id)

Get Coupon Category

Get a single coupon category by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_category_public import CouponCategoryPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    category_id = 'category_id_example' # str | 

    try:
        # Get Coupon Category
        api_response = api_instance.get_coupon_category_service(category_id)
        print("The response of CouponsApi->get_coupon_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->get_coupon_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 

### Return type

[**CouponCategoryPublic**](CouponCategoryPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coupon_service**
> CouponPublic get_coupon_service(coupon_id)

Get Coupon By Id

Retrieve a single coupon by id, constrained by service scope for non-superadmin principals.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_public import CouponPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    coupon_id = 'coupon_id_example' # str | 

    try:
        # Get Coupon By Id
        api_response = api_instance.get_coupon_service(coupon_id)
        print("The response of CouponsApi->get_coupon_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->get_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_id** | **str**|  | 

### Return type

[**CouponPublic**](CouponPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coupons_service**
> PaginatedResultCouponPublicExtended get_coupons_service(service_ids=service_ids, article_id=article_id, article_extension_id=article_extension_id, article_category_id=article_category_id, include_global=include_global, coupon_category_ids=coupon_category_ids, is_global=is_global, has_category=has_category, search=search, offset=offset, limit=limit)

Get Coupons

Return a paginated list of coupons accessible to the caller.

Service callers will be constrained to their permitted services via
`permitted_service_ids_or_all_cached`.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_coupon_public_extended import PaginatedResultCouponPublicExtended
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    article_id = 'article_id_example' # str | Filter by article id (optional)
    article_extension_id = 'article_extension_id_example' # str | Filter by article extension id (optional)
    article_category_id = 'article_category_id_example' # str | Filter by article category id (optional)
    include_global = True # bool | Include global coupons (optional)
    coupon_category_ids = ['coupon_category_ids_example'] # List[str] | Only coupons of these coupon categories (optional)
    is_global = True # bool | true: only global coupons, false: only non-global coupons (optional)
    has_category = True # bool | true: only coupons with a category, false: only coupons without one (optional)
    search = 'search_example' # str | Search coupons for their name, description, code, value or category name (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Coupons
        api_response = api_instance.get_coupons_service(service_ids=service_ids, article_id=article_id, article_extension_id=article_extension_id, article_category_id=article_category_id, include_global=include_global, coupon_category_ids=coupon_category_ids, is_global=is_global, has_category=has_category, search=search, offset=offset, limit=limit)
        print("The response of CouponsApi->get_coupons_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->get_coupons_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **article_id** | **str**| Filter by article id | [optional] 
 **article_extension_id** | **str**| Filter by article extension id | [optional] 
 **article_category_id** | **str**| Filter by article category id | [optional] 
 **include_global** | **bool**| Include global coupons | [optional] 
 **coupon_category_ids** | [**List[str]**](str.md)| Only coupons of these coupon categories | [optional] 
 **is_global** | **bool**| true: only global coupons, false: only non-global coupons | [optional] 
 **has_category** | **bool**| true: only coupons with a category, false: only coupons without one | [optional] 
 **search** | **str**| Search coupons for their name, description, code, value or category name | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCouponPublicExtended**](PaginatedResultCouponPublicExtended.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_coupon_categories_service**
> PaginatedResultCouponCategoryPublicExtended list_coupon_categories_service(service_ids=service_ids, search=search, offset=offset, limit=limit)

List Coupon Categories

List all coupon categories accessible to the current user.

Args:
    session: Database session
    principal: Logged in principal
    scope_service_ids: Service IDs the admin has access to
    service_ids: List of service IDs you want to fetch the coupon categories for
    offset: Pagination offset
    limit: Pagination limit

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_coupon_category_public_extended import PaginatedResultCouponCategoryPublicExtended
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # List Coupon Categories
        api_response = api_instance.list_coupon_categories_service(service_ids=service_ids, search=search, offset=offset, limit=limit)
        print("The response of CouponsApi->list_coupon_categories_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->list_coupon_categories_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCouponCategoryPublicExtended**](PaginatedResultCouponCategoryPublicExtended.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_coupon_category_service**
> CouponCategoryPublic update_coupon_category_service(category_id, coupon_category_update)

Update Coupon Category

Update an existing coupon category.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_category_public import CouponCategoryPublic
from tiru_pay_service_api.models.coupon_category_update import CouponCategoryUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    category_id = 'category_id_example' # str | 
    coupon_category_update = tiru_pay_service_api.CouponCategoryUpdate() # CouponCategoryUpdate | 

    try:
        # Update Coupon Category
        api_response = api_instance.update_coupon_category_service(category_id, coupon_category_update)
        print("The response of CouponsApi->update_coupon_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->update_coupon_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 
 **coupon_category_update** | [**CouponCategoryUpdate**](CouponCategoryUpdate.md)|  | 

### Return type

[**CouponCategoryPublic**](CouponCategoryPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_coupon_service**
> CouponPublic update_coupon_service(coupon_id, coupon_update)

Update Coupon

Update a coupon.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_public import CouponPublic
from tiru_pay_service_api.models.coupon_update import CouponUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    coupon_id = 'coupon_id_example' # str | 
    coupon_update = tiru_pay_service_api.CouponUpdate() # CouponUpdate | 

    try:
        # Update Coupon
        api_response = api_instance.update_coupon_service(coupon_id, coupon_update)
        print("The response of CouponsApi->update_coupon_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->update_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_id** | **str**|  | 
 **coupon_update** | [**CouponUpdate**](CouponUpdate.md)|  | 

### Return type

[**CouponPublic**](CouponPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_coupon_service**
> CouponValidateResponse validate_coupon_service(coupon_id, coupon_validate_request)

Validate Coupon

Service endpoint to check coupon applicability and preview discount.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.coupon_validate_request import CouponValidateRequest
from tiru_pay_service_api.models.coupon_validate_response import CouponValidateResponse
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.CouponsApi(api_client)
    coupon_id = 'coupon_id_example' # str | 
    coupon_validate_request = tiru_pay_service_api.CouponValidateRequest() # CouponValidateRequest | 

    try:
        # Validate Coupon
        api_response = api_instance.validate_coupon_service(coupon_id, coupon_validate_request)
        print("The response of CouponsApi->validate_coupon_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CouponsApi->validate_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_id** | **str**|  | 
 **coupon_validate_request** | [**CouponValidateRequest**](CouponValidateRequest.md)|  | 

### Return type

[**CouponValidateResponse**](CouponValidateResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

