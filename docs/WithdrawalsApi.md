# tiru_pay_service_api.WithdrawalsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_expired_withdrawal_service**](WithdrawalsApi.md#accept_expired_withdrawal_service) | **POST** /withdrawals/{withdrawal_request_id}/accept-expired | Accept Expired Withdrawal (Service)
[**activate_withdrawal_config_service**](WithdrawalsApi.md#activate_withdrawal_config_service) | **POST** /withdrawals/config/{config_id}/activate | Activate Withdrawal Config Draft
[**archive_withdrawal_config_service**](WithdrawalsApi.md#archive_withdrawal_config_service) | **POST** /withdrawals/config/{config_id}/archive | Archive Withdrawal Config
[**complete_withdrawal_service**](WithdrawalsApi.md#complete_withdrawal_service) | **POST** /withdrawals/{withdrawal_request_id}/complete | Complete Withdrawal (Service)
[**create_withdrawal_config_service**](WithdrawalsApi.md#create_withdrawal_config_service) | **POST** /withdrawals/config | Create Withdrawal Config
[**get_withdrawal_request_service**](WithdrawalsApi.md#get_withdrawal_request_service) | **GET** /withdrawals/{withdrawal_request_id} | Get Withdrawal Request
[**list_withdrawal_configs_service**](WithdrawalsApi.md#list_withdrawal_configs_service) | **GET** /withdrawals/config | List Withdrawal Configs
[**list_withdrawal_requests_service**](WithdrawalsApi.md#list_withdrawal_requests_service) | **GET** /withdrawals | List Withdrawal Requests
[**reject_withdrawal_service**](WithdrawalsApi.md#reject_withdrawal_service) | **POST** /withdrawals/{withdrawal_request_id}/reject | Reject Withdrawal (Service)
[**update_withdrawal_config_draft_service**](WithdrawalsApi.md#update_withdrawal_config_draft_service) | **PATCH** /withdrawals/config/{config_id} | Update Withdrawal Config Draft


# **accept_expired_withdrawal_service**
> WithdrawalRequestPublic accept_expired_withdrawal_service(withdrawal_request_id)

Accept Expired Withdrawal (Service)

Processes an expired withdrawal request (submitted, but never confirmed by the customer) as if it had been confirmed.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.withdrawal_request_public import WithdrawalRequestPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    withdrawal_request_id = 'withdrawal_request_id_example' # str | 

    try:
        # Accept Expired Withdrawal (Service)
        api_response = api_instance.accept_expired_withdrawal_service(withdrawal_request_id)
        print("The response of WithdrawalsApi->accept_expired_withdrawal_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->accept_expired_withdrawal_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **withdrawal_request_id** | **str**|  | 

### Return type

[**WithdrawalRequestPublic**](WithdrawalRequestPublic.md)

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

# **activate_withdrawal_config_service**
> ArticleWithdrawalConfigPublic activate_withdrawal_config_service(config_id)

Activate Withdrawal Config Draft

Activate a DRAFT config. The current ACTIVE config (if any) moves to SUPERSEDED.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_withdrawal_config_public import ArticleWithdrawalConfigPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    config_id = 'config_id_example' # str | 

    try:
        # Activate Withdrawal Config Draft
        api_response = api_instance.activate_withdrawal_config_service(config_id)
        print("The response of WithdrawalsApi->activate_withdrawal_config_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->activate_withdrawal_config_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **config_id** | **str**|  | 

### Return type

[**ArticleWithdrawalConfigPublic**](ArticleWithdrawalConfigPublic.md)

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

# **archive_withdrawal_config_service**
> ArticleWithdrawalConfigPublic archive_withdrawal_config_service(config_id)

Archive Withdrawal Config

Archive an ACTIVE or DRAFT config. Existing withdrawal requests are unaffected.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_withdrawal_config_public import ArticleWithdrawalConfigPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    config_id = 'config_id_example' # str | 

    try:
        # Archive Withdrawal Config
        api_response = api_instance.archive_withdrawal_config_service(config_id)
        print("The response of WithdrawalsApi->archive_withdrawal_config_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->archive_withdrawal_config_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **config_id** | **str**|  | 

### Return type

[**ArticleWithdrawalConfigPublic**](ArticleWithdrawalConfigPublic.md)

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

# **complete_withdrawal_service**
> WithdrawalRequestPublic complete_withdrawal_service(withdrawal_request_id, service_complete_withdrawal_request)

Complete Withdrawal (Service)

NOTIFY mode: manually mark a withdrawal as completed. Optionally reference an external_refund_id.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_complete_withdrawal_request import ServiceCompleteWithdrawalRequest
from tiru_pay_service_api.models.withdrawal_request_public import WithdrawalRequestPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    withdrawal_request_id = 'withdrawal_request_id_example' # str | 
    service_complete_withdrawal_request = tiru_pay_service_api.ServiceCompleteWithdrawalRequest() # ServiceCompleteWithdrawalRequest | 

    try:
        # Complete Withdrawal (Service)
        api_response = api_instance.complete_withdrawal_service(withdrawal_request_id, service_complete_withdrawal_request)
        print("The response of WithdrawalsApi->complete_withdrawal_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->complete_withdrawal_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **withdrawal_request_id** | **str**|  | 
 **service_complete_withdrawal_request** | [**ServiceCompleteWithdrawalRequest**](ServiceCompleteWithdrawalRequest.md)|  | 

### Return type

[**WithdrawalRequestPublic**](WithdrawalRequestPublic.md)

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

# **create_withdrawal_config_service**
> ArticleWithdrawalConfigPublic create_withdrawal_config_service(article_withdrawal_config_create)

Create Withdrawal Config

Create a per-article withdrawal configuration (country_code=None acts as fallback for all countries).

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_withdrawal_config_create import ArticleWithdrawalConfigCreate
from tiru_pay_service_api.models.article_withdrawal_config_public import ArticleWithdrawalConfigPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    article_withdrawal_config_create = tiru_pay_service_api.ArticleWithdrawalConfigCreate() # ArticleWithdrawalConfigCreate | 

    try:
        # Create Withdrawal Config
        api_response = api_instance.create_withdrawal_config_service(article_withdrawal_config_create)
        print("The response of WithdrawalsApi->create_withdrawal_config_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->create_withdrawal_config_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_withdrawal_config_create** | [**ArticleWithdrawalConfigCreate**](ArticleWithdrawalConfigCreate.md)|  | 

### Return type

[**ArticleWithdrawalConfigPublic**](ArticleWithdrawalConfigPublic.md)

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

# **get_withdrawal_request_service**
> WithdrawalRequestPublic get_withdrawal_request_service(withdrawal_request_id)

Get Withdrawal Request

Retrieve a single withdrawal request by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.withdrawal_request_public import WithdrawalRequestPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    withdrawal_request_id = 'withdrawal_request_id_example' # str | 

    try:
        # Get Withdrawal Request
        api_response = api_instance.get_withdrawal_request_service(withdrawal_request_id)
        print("The response of WithdrawalsApi->get_withdrawal_request_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->get_withdrawal_request_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **withdrawal_request_id** | **str**|  | 

### Return type

[**WithdrawalRequestPublic**](WithdrawalRequestPublic.md)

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

# **list_withdrawal_configs_service**
> List[ArticleWithdrawalConfigPublic] list_withdrawal_configs_service(service_id, article_id=article_id, offset=offset, limit=limit)

List Withdrawal Configs

List all non-deleted withdrawal configs for a service, optionally filtered by article.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_withdrawal_config_public import ArticleWithdrawalConfigPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    service_id = 'service_id_example' # str | Service ID
    article_id = 'article_id_example' # str |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 100 # int |  (optional) (default to 100)

    try:
        # List Withdrawal Configs
        api_response = api_instance.list_withdrawal_configs_service(service_id, article_id=article_id, offset=offset, limit=limit)
        print("The response of WithdrawalsApi->list_withdrawal_configs_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->list_withdrawal_configs_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**| Service ID | 
 **article_id** | **str**|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 100]

### Return type

[**List[ArticleWithdrawalConfigPublic]**](ArticleWithdrawalConfigPublic.md)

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

# **list_withdrawal_requests_service**
> PaginatedResultWithdrawalRequestPublic list_withdrawal_requests_service(service_id=service_id, order_id=order_id, customer_id=customer_id, withdrawal_status=withdrawal_status, offset=offset, limit=limit, testmode=testmode)

List Withdrawal Requests

List withdrawal requests with optional filters for service, order, customer and status,
newest first.

Args:
    session: Database session.
    principal: The authenticated principal.
    scope_service_ids: Services the principal may access, or None for all.
    service_id: Restrict to one service.
    order_id: Restrict to one order.
    customer_id: Restrict to one customer.
    withdrawal_status: Restrict to these statuses.
    offset: Pagination offset.
    limit: Pagination limit.
    testmode: Admin-only override of the live/testmode view.

Returns:
    PaginatedResult of withdrawal requests.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_withdrawal_request_public import PaginatedResultWithdrawalRequestPublic
from tiru_pay_service_api.models.withdrawal_status import WithdrawalStatus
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    service_id = 'service_id_example' # str |  (optional)
    order_id = 'order_id_example' # str |  (optional)
    customer_id = 'customer_id_example' # str |  (optional)
    withdrawal_status = [tiru_pay_service_api.WithdrawalStatus()] # List[WithdrawalStatus] | Only requests in one of these statuses; repeat the parameter for several (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 100 # int |  (optional) (default to 100)
    testmode = True # bool | ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live withdrawal requests explicitly. Ignored for other roles. (optional)

    try:
        # List Withdrawal Requests
        api_response = api_instance.list_withdrawal_requests_service(service_id=service_id, order_id=order_id, customer_id=customer_id, withdrawal_status=withdrawal_status, offset=offset, limit=limit, testmode=testmode)
        print("The response of WithdrawalsApi->list_withdrawal_requests_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->list_withdrawal_requests_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | [optional] 
 **order_id** | **str**|  | [optional] 
 **customer_id** | **str**|  | [optional] 
 **withdrawal_status** | [**List[WithdrawalStatus]**](WithdrawalStatus.md)| Only requests in one of these statuses; repeat the parameter for several | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 100]
 **testmode** | **bool**| ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live withdrawal requests explicitly. Ignored for other roles. | [optional] 

### Return type

[**PaginatedResultWithdrawalRequestPublic**](PaginatedResultWithdrawalRequestPublic.md)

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

# **reject_withdrawal_service**
> WithdrawalRequestPublic reject_withdrawal_service(withdrawal_request_id, service_reject_withdrawal_request)

Reject Withdrawal (Service)

Reject a withdrawal request. Always sends a rejection webhook regardless of AUTO/NOTIFY mode.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_reject_withdrawal_request import ServiceRejectWithdrawalRequest
from tiru_pay_service_api.models.withdrawal_request_public import WithdrawalRequestPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    withdrawal_request_id = 'withdrawal_request_id_example' # str | 
    service_reject_withdrawal_request = tiru_pay_service_api.ServiceRejectWithdrawalRequest() # ServiceRejectWithdrawalRequest | 

    try:
        # Reject Withdrawal (Service)
        api_response = api_instance.reject_withdrawal_service(withdrawal_request_id, service_reject_withdrawal_request)
        print("The response of WithdrawalsApi->reject_withdrawal_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->reject_withdrawal_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **withdrawal_request_id** | **str**|  | 
 **service_reject_withdrawal_request** | [**ServiceRejectWithdrawalRequest**](ServiceRejectWithdrawalRequest.md)|  | 

### Return type

[**WithdrawalRequestPublic**](WithdrawalRequestPublic.md)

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

# **update_withdrawal_config_draft_service**
> ArticleWithdrawalConfigPublic update_withdrawal_config_draft_service(config_id, article_withdrawal_config_draft_update)

Update Withdrawal Config Draft

Update fields on a DRAFT config. Rejected if the config is not in DRAFT status.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_withdrawal_config_draft_update import ArticleWithdrawalConfigDraftUpdate
from tiru_pay_service_api.models.article_withdrawal_config_public import ArticleWithdrawalConfigPublic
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
    api_instance = tiru_pay_service_api.WithdrawalsApi(api_client)
    config_id = 'config_id_example' # str | 
    article_withdrawal_config_draft_update = tiru_pay_service_api.ArticleWithdrawalConfigDraftUpdate() # ArticleWithdrawalConfigDraftUpdate | 

    try:
        # Update Withdrawal Config Draft
        api_response = api_instance.update_withdrawal_config_draft_service(config_id, article_withdrawal_config_draft_update)
        print("The response of WithdrawalsApi->update_withdrawal_config_draft_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->update_withdrawal_config_draft_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **config_id** | **str**|  | 
 **article_withdrawal_config_draft_update** | [**ArticleWithdrawalConfigDraftUpdate**](ArticleWithdrawalConfigDraftUpdate.md)|  | 

### Return type

[**ArticleWithdrawalConfigPublic**](ArticleWithdrawalConfigPublic.md)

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

