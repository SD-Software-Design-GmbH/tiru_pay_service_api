# tiru_pay_service_api.UsersApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_user_service**](UsersApi.md#create_user_service) | **POST** /users/ | Create User
[**get_current_user_service**](UsersApi.md#get_current_user_service) | **GET** /users/me | Get Current User
[**get_user_customers_service**](UsersApi.md#get_user_customers_service) | **GET** /users/{user_id}/customers | Get User Customers
[**get_user_service**](UsersApi.md#get_user_service) | **GET** /users/{user_id} | Get User
[**link_user_customer_service**](UsersApi.md#link_user_customer_service) | **POST** /users/{user_id}/customers | Link Customer To User
[**list_users_service**](UsersApi.md#list_users_service) | **GET** /users/ | List Users
[**unlink_user_customer_service**](UsersApi.md#unlink_user_customer_service) | **DELETE** /users/{user_id}/customers/{customer_id} | Unlink Customer From User
[**update_user_service**](UsersApi.md#update_user_service) | **PUT** /users/{user_id} | Update User


# **create_user_service**
> UserBase create_user_service(body_create_user_service)

Create User

Create a user and link to a service in the caller's scope. Use /identity/token/exchange for normal user creation.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.body_create_user_service import BodyCreateUserService
from tiru_pay_service_api.models.user_base import UserBase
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
    api_instance = tiru_pay_service_api.UsersApi(api_client)
    body_create_user_service = tiru_pay_service_api.BodyCreateUserService() # BodyCreateUserService | 

    try:
        # Create User
        api_response = api_instance.create_user_service(body_create_user_service)
        print("The response of UsersApi->create_user_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->create_user_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body_create_user_service** | [**BodyCreateUserService**](BodyCreateUserService.md)|  | 

### Return type

[**UserBase**](UserBase.md)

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

# **get_current_user_service**
> UserDetailedPublic get_current_user_service()

Get Current User

Get the current authenticated user

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.user_detailed_public import UserDetailedPublic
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
    api_instance = tiru_pay_service_api.UsersApi(api_client)

    try:
        # Get Current User
        api_response = api_instance.get_current_user_service()
        print("The response of UsersApi->get_current_user_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->get_current_user_service: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**UserDetailedPublic**](UserDetailedPublic.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_user_customers_service**
> PaginatedResultCustomerPublic get_user_customers_service(user_id, service_id=service_id, offset=offset, limit=limit)

Get User Customers

Get customers associated with a user

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_customer_public import PaginatedResultCustomerPublic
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
    api_instance = tiru_pay_service_api.UsersApi(api_client)
    user_id = 'user_id_example' # str | 
    service_id = 'service_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get User Customers
        api_response = api_instance.get_user_customers_service(user_id, service_id=service_id, offset=offset, limit=limit)
        print("The response of UsersApi->get_user_customers_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->get_user_customers_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**|  | 
 **service_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCustomerPublic**](PaginatedResultCustomerPublic.md)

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

# **get_user_service**
> UserDetailedPublic get_user_service(user_id)

Get User

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.user_detailed_public import UserDetailedPublic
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
    api_instance = tiru_pay_service_api.UsersApi(api_client)
    user_id = 'user_id_example' # str | 

    try:
        # Get User
        api_response = api_instance.get_user_service(user_id)
        print("The response of UsersApi->get_user_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->get_user_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**|  | 

### Return type

[**UserDetailedPublic**](UserDetailedPublic.md)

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

# **link_user_customer_service**
> bool link_user_customer_service(user_id, body_link_user_customer_service)

Link Customer To User

Add a customer to a user within the caller's service scope

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.body_link_user_customer_service import BodyLinkUserCustomerService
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
    api_instance = tiru_pay_service_api.UsersApi(api_client)
    user_id = 'user_id_example' # str | 
    body_link_user_customer_service = tiru_pay_service_api.BodyLinkUserCustomerService() # BodyLinkUserCustomerService | 

    try:
        # Link Customer To User
        api_response = api_instance.link_user_customer_service(user_id, body_link_user_customer_service)
        print("The response of UsersApi->link_user_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->link_user_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**|  | 
 **body_link_user_customer_service** | [**BodyLinkUserCustomerService**](BodyLinkUserCustomerService.md)|  | 

### Return type

**bool**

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

# **list_users_service**
> PaginatedResultUserBase list_users_service(service_ids=service_ids, search=search, limit=limit, offset=offset, testmode=testmode)

List Users

List all users for service

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_user_base import PaginatedResultUserBase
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
    api_instance = tiru_pay_service_api.UsersApi(api_client)
    service_ids = ['service_ids_example'] # List[str] | Filter users linked to these service IDs (optional)
    search = 'search_example' # str | Search term to filter users by name or email (optional)
    limit = 100 # int | Pagination limit (optional) (default to 100)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    testmode = True # bool | ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live users explicitly. Ignored for other roles. (optional)

    try:
        # List Users
        api_response = api_instance.list_users_service(service_ids=service_ids, search=search, limit=limit, offset=offset, testmode=testmode)
        print("The response of UsersApi->list_users_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->list_users_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)| Filter users linked to these service IDs | [optional] 
 **search** | **str**| Search term to filter users by name or email | [optional] 
 **limit** | **int**| Pagination limit | [optional] [default to 100]
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **testmode** | **bool**| ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live users explicitly. Ignored for other roles. | [optional] 

### Return type

[**PaginatedResultUserBase**](PaginatedResultUserBase.md)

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

# **unlink_user_customer_service**
> bool unlink_user_customer_service(user_id, customer_id)

Unlink Customer From User

Unlinks a customer from user; does NOT delete the customer.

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
    api_instance = tiru_pay_service_api.UsersApi(api_client)
    user_id = 'user_id_example' # str | 
    customer_id = 'customer_id_example' # str | 

    try:
        # Unlink Customer From User
        api_response = api_instance.unlink_user_customer_service(user_id, customer_id)
        print("The response of UsersApi->unlink_user_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->unlink_user_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**|  | 
 **customer_id** | **str**|  | 

### Return type

**bool**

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

# **update_user_service**
> UserBase update_user_service(user_id, user_base)

Update User

Update an existing user within service scope

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.user_base import UserBase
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
    api_instance = tiru_pay_service_api.UsersApi(api_client)
    user_id = 'user_id_example' # str | 
    user_base = tiru_pay_service_api.UserBase() # UserBase | 

    try:
        # Update User
        api_response = api_instance.update_user_service(user_id, user_base)
        print("The response of UsersApi->update_user_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->update_user_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**|  | 
 **user_base** | [**UserBase**](UserBase.md)|  | 

### Return type

[**UserBase**](UserBase.md)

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

