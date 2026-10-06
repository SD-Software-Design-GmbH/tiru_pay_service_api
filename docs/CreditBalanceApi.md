# tiru_pay_service_api.CreditBalanceApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_credit_balance_sufficient_service**](CreditBalanceApi.md#check_credit_balance_sufficient_service) | **GET** /credit-balance/{customer_id}/check | Check If Credit Balance Is Sufficient
[**get_conversion_request_service**](CreditBalanceApi.md#get_conversion_request_service) | **GET** /credit-balance/conversion-requests/{conversion_request_id} | Get A Currency Conversion Request
[**get_conversion_requests_service**](CreditBalanceApi.md#get_conversion_requests_service) | **GET** /credit-balance/conversion-requests | List Currency Conversion Requests
[**get_credit_balance_freeze_service**](CreditBalanceApi.md#get_credit_balance_freeze_service) | **GET** /credit-balance/{customer_id}/freezes/{freeze_id} | Get Credit Balance Freeze
[**get_credit_balance_freezes_service**](CreditBalanceApi.md#get_credit_balance_freezes_service) | **GET** /credit-balance/{customer_id}/freezes | Get Credit Balance Freezes
[**get_credit_balance_service**](CreditBalanceApi.md#get_credit_balance_service) | **GET** /credit-balance/{customer_id} | Get Credit Balances For A Customer
[**get_credit_transactions_service**](CreditBalanceApi.md#get_credit_transactions_service) | **GET** /credit-balance/{customer_id}/transactions | Get Credit Transaction History


# **check_credit_balance_sufficient_service**
> bool check_credit_balance_sufficient_service(customer_id, amount)

Check If Credit Balance Is Sufficient

Check if a customer's Credit balance has sufficient funds for a deduction.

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
    api_instance = tiru_pay_service_api.CreditBalanceApi(api_client)
    customer_id = 'customer_id_example' # str | 
    amount = tiru_pay_service_api.Amount() # Amount | Amount to check against the balance

    try:
        # Check If Credit Balance Is Sufficient
        api_response = api_instance.check_credit_balance_sufficient_service(customer_id, amount)
        print("The response of CreditBalanceApi->check_credit_balance_sufficient_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CreditBalanceApi->check_credit_balance_sufficient_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **amount** | [**Amount**](.md)| Amount to check against the balance | 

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

# **get_conversion_request_service**
> CurrencyConversionRequestPublic get_conversion_request_service(conversion_request_id)

Get A Currency Conversion Request

Get a single currency conversion request by ID, e.g. to review it before executing/rejecting.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.currency_conversion_request_public import CurrencyConversionRequestPublic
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
    api_instance = tiru_pay_service_api.CreditBalanceApi(api_client)
    conversion_request_id = 'conversion_request_id_example' # str | 

    try:
        # Get A Currency Conversion Request
        api_response = api_instance.get_conversion_request_service(conversion_request_id)
        print("The response of CreditBalanceApi->get_conversion_request_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CreditBalanceApi->get_conversion_request_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversion_request_id** | **str**|  | 

### Return type

[**CurrencyConversionRequestPublic**](CurrencyConversionRequestPublic.md)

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

# **get_conversion_requests_service**
> PaginatedResultCurrencyConversionRequestPublic get_conversion_requests_service(customer_id=customer_id, statuses=statuses, search=search, offset=offset, limit=limit)

List Currency Conversion Requests

List currency conversion requests.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.conversion_request_status import ConversionRequestStatus
from tiru_pay_service_api.models.paginated_result_currency_conversion_request_public import PaginatedResultCurrencyConversionRequestPublic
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
    api_instance = tiru_pay_service_api.CreditBalanceApi(api_client)
    customer_id = 'customer_id_example' # str | Filter by customer ID (optional)
    statuses = [tiru_pay_service_api.ConversionRequestStatus()] # List[ConversionRequestStatus] | Filter by request status (optional)
    search = 'search_example' # str | Free-text search on id, customer_id, source_transaction_id, target_transaction_id, source_currency, target_currency, rejection_reason.  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # List Currency Conversion Requests
        api_response = api_instance.get_conversion_requests_service(customer_id=customer_id, statuses=statuses, search=search, offset=offset, limit=limit)
        print("The response of CreditBalanceApi->get_conversion_requests_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CreditBalanceApi->get_conversion_requests_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**| Filter by customer ID | [optional] 
 **statuses** | [**List[ConversionRequestStatus]**](ConversionRequestStatus.md)| Filter by request status | [optional] 
 **search** | **str**| Free-text search on id, customer_id, source_transaction_id, target_transaction_id, source_currency, target_currency, rejection_reason.  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCurrencyConversionRequestPublic**](PaginatedResultCurrencyConversionRequestPublic.md)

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

# **get_credit_balance_freeze_service**
> CreditBalanceFreezePublic get_credit_balance_freeze_service(customer_id, freeze_id)

Get Credit Balance Freeze

Get a specific freeze for a customer's Credit balance.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.credit_balance_freeze_public import CreditBalanceFreezePublic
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
    api_instance = tiru_pay_service_api.CreditBalanceApi(api_client)
    customer_id = 'customer_id_example' # str | 
    freeze_id = 'freeze_id_example' # str | 

    try:
        # Get Credit Balance Freeze
        api_response = api_instance.get_credit_balance_freeze_service(customer_id, freeze_id)
        print("The response of CreditBalanceApi->get_credit_balance_freeze_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CreditBalanceApi->get_credit_balance_freeze_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **freeze_id** | **str**|  | 

### Return type

[**CreditBalanceFreezePublic**](CreditBalanceFreezePublic.md)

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

# **get_credit_balance_freezes_service**
> PaginatedResultCreditBalanceFreezePublic get_credit_balance_freezes_service(customer_id, statuses=statuses, offset=offset, limit=limit)

Get Credit Balance Freezes

Get freezes for a customer's Credit balance with optional status filtering.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.freeze_status import FreezeStatus
from tiru_pay_service_api.models.paginated_result_credit_balance_freeze_public import PaginatedResultCreditBalanceFreezePublic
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
    api_instance = tiru_pay_service_api.CreditBalanceApi(api_client)
    customer_id = 'customer_id_example' # str | 
    statuses = [tiru_pay_service_api.FreezeStatus()] # List[FreezeStatus] | Filter by freeze status (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Credit Balance Freezes
        api_response = api_instance.get_credit_balance_freezes_service(customer_id, statuses=statuses, offset=offset, limit=limit)
        print("The response of CreditBalanceApi->get_credit_balance_freezes_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CreditBalanceApi->get_credit_balance_freezes_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **statuses** | [**List[FreezeStatus]**](FreezeStatus.md)| Filter by freeze status | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCreditBalanceFreezePublic**](PaginatedResultCreditBalanceFreezePublic.md)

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

# **get_credit_balance_service**
> List[CreditBalancePublic] get_credit_balance_service(customer_id, currency_code=currency_code)

Get Credit Balances For A Customer

Get all Credit balances for a customer. Optionally filter by currency.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.credit_balance_public import CreditBalancePublic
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
    api_instance = tiru_pay_service_api.CreditBalanceApi(api_client)
    customer_id = 'customer_id_example' # str | 
    currency_code = 'currency_code_example' # str | Filter by currency (e.g. EUR, USD) (optional)

    try:
        # Get Credit Balances For A Customer
        api_response = api_instance.get_credit_balance_service(customer_id, currency_code=currency_code)
        print("The response of CreditBalanceApi->get_credit_balance_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CreditBalanceApi->get_credit_balance_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **currency_code** | **str**| Filter by currency (e.g. EUR, USD) | [optional] 

### Return type

[**List[CreditBalancePublic]**](CreditBalancePublic.md)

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

# **get_credit_transactions_service**
> PaginatedResultCreditTransactionPublic get_credit_transactions_service(customer_id, offset=offset, limit=limit)

Get Credit Transaction History

Get transaction history for a customer's Credit balance.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_credit_transaction_public import PaginatedResultCreditTransactionPublic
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
    api_instance = tiru_pay_service_api.CreditBalanceApi(api_client)
    customer_id = 'customer_id_example' # str | 
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Credit Transaction History
        api_response = api_instance.get_credit_transactions_service(customer_id, offset=offset, limit=limit)
        print("The response of CreditBalanceApi->get_credit_transactions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CreditBalanceApi->get_credit_transactions_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCreditTransactionPublic**](PaginatedResultCreditTransactionPublic.md)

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

