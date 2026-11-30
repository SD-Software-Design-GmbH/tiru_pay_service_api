# tiru_pay_service_api.PriceChangesApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_price_change_group_service**](PriceChangesApi.md#cancel_price_change_group_service) | **POST** /price-changes/groups/{group_id}/cancel | Cancel Price Change Group
[**create_price_change_group_service**](PriceChangesApi.md#create_price_change_group_service) | **POST** /price-changes/groups | Create Price Change Group
[**create_special_termination_right_service**](PriceChangesApi.md#create_special_termination_right_service) | **POST** /price-changes/groups/{group_id}/termination-rights | Create Special Termination Right
[**delete_special_termination_right_service**](PriceChangesApi.md#delete_special_termination_right_service) | **DELETE** /price-changes/termination-rights/{right_id} | Delete Special Termination Right
[**exercise_special_termination_right_service**](PriceChangesApi.md#exercise_special_termination_right_service) | **POST** /price-changes/customers/{customer_id}/exercise-termination | Exercise Special Termination Right
[**get_pending_price_changes_customer_service**](PriceChangesApi.md#get_pending_price_changes_customer_service) | **GET** /price-changes/customers/{customer_id}/pending | Get Pending Price Changes For Customer
[**get_price_change_consents_service**](PriceChangesApi.md#get_price_change_consents_service) | **GET** /price-changes/consents | Get Price Change Consents
[**get_price_change_group_consents_service**](PriceChangesApi.md#get_price_change_group_consents_service) | **GET** /price-changes/groups/{group_id}/consents | List Price Change Group Consents
[**get_price_change_group_impact_service**](PriceChangesApi.md#get_price_change_group_impact_service) | **GET** /price-changes/groups/{group_id}/impact | Get Price Change Group Impact
[**get_price_change_group_service**](PriceChangesApi.md#get_price_change_group_service) | **GET** /price-changes/groups/{group_id} | Get Price Change Group
[**get_price_change_groups_service**](PriceChangesApi.md#get_price_change_groups_service) | **GET** /price-changes/groups | Get Price Change Groups
[**get_special_termination_right_service**](PriceChangesApi.md#get_special_termination_right_service) | **GET** /price-changes/termination-rights/{right_id} | Get Special Termination Right
[**get_special_termination_rights_service**](PriceChangesApi.md#get_special_termination_rights_service) | **GET** /price-changes/groups/{group_id}/termination-rights | Get Special Termination Rights
[**publish_price_change_group_service**](PriceChangesApi.md#publish_price_change_group_service) | **POST** /price-changes/groups/{group_id}/publish | Publish Price Change Group
[**submit_price_change_consent_service**](PriceChangesApi.md#submit_price_change_consent_service) | **POST** /price-changes/customers/{customer_id}/consent | Submit Price Change Consent
[**update_price_change_group_service**](PriceChangesApi.md#update_price_change_group_service) | **PATCH** /price-changes/groups/{group_id} | Update Price Change Group


# **cancel_price_change_group_service**
> PriceChangeGroupPublic cancel_price_change_group_service(group_id)

Cancel Price Change Group

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.price_change_group_public import PriceChangeGroupPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 

    try:
        # Cancel Price Change Group
        api_response = api_instance.cancel_price_change_group_service(group_id)
        print("The response of PriceChangesApi->cancel_price_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->cancel_price_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 

### Return type

[**PriceChangeGroupPublic**](PriceChangeGroupPublic.md)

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

# **create_price_change_group_service**
> PriceChangeGroupPublic create_price_change_group_service(service_id, price_change_group_create)

Create Price Change Group

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.price_change_group_create import PriceChangeGroupCreate
from tiru_pay_service_api.models.price_change_group_public import PriceChangeGroupPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    service_id = 'service_id_example' # str | Service ID to create the group for
    price_change_group_create = tiru_pay_service_api.PriceChangeGroupCreate() # PriceChangeGroupCreate | 

    try:
        # Create Price Change Group
        api_response = api_instance.create_price_change_group_service(service_id, price_change_group_create)
        print("The response of PriceChangesApi->create_price_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->create_price_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**| Service ID to create the group for | 
 **price_change_group_create** | [**PriceChangeGroupCreate**](PriceChangeGroupCreate.md)|  | 

### Return type

[**PriceChangeGroupPublic**](PriceChangeGroupPublic.md)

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

# **create_special_termination_right_service**
> SpecialTerminationRightPublic create_special_termination_right_service(group_id, special_termination_right_create)

Create Special Termination Right

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.special_termination_right_create import SpecialTerminationRightCreate
from tiru_pay_service_api.models.special_termination_right_public import SpecialTerminationRightPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 
    special_termination_right_create = tiru_pay_service_api.SpecialTerminationRightCreate() # SpecialTerminationRightCreate | 

    try:
        # Create Special Termination Right
        api_response = api_instance.create_special_termination_right_service(group_id, special_termination_right_create)
        print("The response of PriceChangesApi->create_special_termination_right_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->create_special_termination_right_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 
 **special_termination_right_create** | [**SpecialTerminationRightCreate**](SpecialTerminationRightCreate.md)|  | 

### Return type

[**SpecialTerminationRightPublic**](SpecialTerminationRightPublic.md)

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

# **delete_special_termination_right_service**
> delete_special_termination_right_service(right_id)

Delete Special Termination Right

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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    right_id = 'right_id_example' # str | 

    try:
        # Delete Special Termination Right
        api_instance.delete_special_termination_right_service(right_id)
    except Exception as e:
        print("Exception when calling PriceChangesApi->delete_special_termination_right_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **right_id** | **str**|  | 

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

# **exercise_special_termination_right_service**
> ExerciseTerminationRightResponse exercise_special_termination_right_service(customer_id, exercise_termination_right_request)

Exercise Special Termination Right

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.exercise_termination_right_request import ExerciseTerminationRightRequest
from tiru_pay_service_api.models.exercise_termination_right_response import ExerciseTerminationRightResponse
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    customer_id = 'customer_id_example' # str | 
    exercise_termination_right_request = tiru_pay_service_api.ExerciseTerminationRightRequest() # ExerciseTerminationRightRequest | 

    try:
        # Exercise Special Termination Right
        api_response = api_instance.exercise_special_termination_right_service(customer_id, exercise_termination_right_request)
        print("The response of PriceChangesApi->exercise_special_termination_right_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->exercise_special_termination_right_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **exercise_termination_right_request** | [**ExerciseTerminationRightRequest**](ExerciseTerminationRightRequest.md)|  | 

### Return type

[**ExerciseTerminationRightResponse**](ExerciseTerminationRightResponse.md)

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

# **get_pending_price_changes_customer_service**
> List[PendingPriceChangePublic] get_pending_price_changes_customer_service(customer_id)

Get Pending Price Changes For Customer

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.pending_price_change_public import PendingPriceChangePublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Get Pending Price Changes For Customer
        api_response = api_instance.get_pending_price_changes_customer_service(customer_id)
        print("The response of PriceChangesApi->get_pending_price_changes_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_pending_price_changes_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 

### Return type

[**List[PendingPriceChangePublic]**](PendingPriceChangePublic.md)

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

# **get_price_change_consents_service**
> PaginatedResultPriceChangeConsentPublic get_price_change_consents_service(service_ids=service_ids, group_id=group_id, status=status, search=search, offset=offset, limit=limit)

Get Price Change Consents

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_price_change_consent_public import PaginatedResultPriceChangeConsentPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] | Filter by service IDs (optional)
    group_id = 'group_id_example' # str | Filter by price change group ID (optional)
    status = tiru_pay_service_api.PriceChangeConsentStatus() # PriceChangeConsentStatus | Filter by consent status (optional)
    search = 'search_example' # str | Search string matched against ID fields and timestamps (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Price Change Consents
        api_response = api_instance.get_price_change_consents_service(service_ids=service_ids, group_id=group_id, status=status, search=search, offset=offset, limit=limit)
        print("The response of PriceChangesApi->get_price_change_consents_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_price_change_consents_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)| Filter by service IDs | [optional] 
 **group_id** | **str**| Filter by price change group ID | [optional] 
 **status** | [**PriceChangeConsentStatus**](.md)| Filter by consent status | [optional] 
 **search** | **str**| Search string matched against ID fields and timestamps | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultPriceChangeConsentPublic**](PaginatedResultPriceChangeConsentPublic.md)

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

# **get_price_change_group_consents_service**
> PaginatedResultPriceChangeGroupConsentPublic get_price_change_group_consents_service(group_id, status=status, country_code=country_code, search=search, offset=offset, limit=limit)

List Price Change Group Consents

The consents of a price change group with the customer who decides and how many of
their subscriptions the group changes. Answered consents come first, newest answer first.

`search` matches the customer's name, company name and email.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_price_change_group_consent_public import PaginatedResultPriceChangeGroupConsentPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 
    status = tiru_pay_service_api.PriceChangeConsentStatus() # PriceChangeConsentStatus |  (optional)
    country_code = 'country_code_example' # str |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List Price Change Group Consents
        api_response = api_instance.get_price_change_group_consents_service(group_id, status=status, country_code=country_code, search=search, offset=offset, limit=limit)
        print("The response of PriceChangesApi->get_price_change_group_consents_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_price_change_group_consents_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 
 **status** | [**PriceChangeConsentStatus**](.md)|  | [optional] 
 **country_code** | **str**|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**PaginatedResultPriceChangeGroupConsentPublic**](PaginatedResultPriceChangeGroupConsentPublic.md)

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

# **get_price_change_group_impact_service**
> PriceChangeGroupImpactPublic get_price_change_group_impact_service(group_id)

Get Price Change Group Impact

Who the price change group affects, its effect on monthly recurring revenue and how
its consents progress, in total and per country.

A draft is a preview of what publishing would reach now. Once published the counts
come from the consents. Revenue is net, per currency without conversion, and only
reported while the new prices are still pending.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.price_change_group_impact_public import PriceChangeGroupImpactPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 

    try:
        # Get Price Change Group Impact
        api_response = api_instance.get_price_change_group_impact_service(group_id)
        print("The response of PriceChangesApi->get_price_change_group_impact_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_price_change_group_impact_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 

### Return type

[**PriceChangeGroupImpactPublic**](PriceChangeGroupImpactPublic.md)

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

# **get_price_change_group_service**
> PriceChangeGroupPublic get_price_change_group_service(group_id)

Get Price Change Group

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.price_change_group_public import PriceChangeGroupPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 

    try:
        # Get Price Change Group
        api_response = api_instance.get_price_change_group_service(group_id)
        print("The response of PriceChangesApi->get_price_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_price_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 

### Return type

[**PriceChangeGroupPublic**](PriceChangeGroupPublic.md)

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

# **get_price_change_groups_service**
> PaginatedResultPriceChangeGroupListItemPublic get_price_change_groups_service(service_id, active_only=active_only, statuses=statuses, search=search, offset=offset, limit=limit)

Get Price Change Groups

List a service's price change groups, newest first, with change and consent counts.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_price_change_group_list_item_public import PaginatedResultPriceChangeGroupListItemPublic
from tiru_pay_service_api.models.price_change_group_status import PriceChangeGroupStatus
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    service_id = 'service_id_example' # str | Service ID
    active_only = False # bool | Only return active groups (optional) (default to False)
    statuses = [tiru_pay_service_api.PriceChangeGroupStatus()] # List[PriceChangeGroupStatus] | Only groups in these statuses (optional)
    search = 'search_example' # str | Matched against the group's name (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Price Change Groups
        api_response = api_instance.get_price_change_groups_service(service_id, active_only=active_only, statuses=statuses, search=search, offset=offset, limit=limit)
        print("The response of PriceChangesApi->get_price_change_groups_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_price_change_groups_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**| Service ID | 
 **active_only** | **bool**| Only return active groups | [optional] [default to False]
 **statuses** | [**List[PriceChangeGroupStatus]**](PriceChangeGroupStatus.md)| Only groups in these statuses | [optional] 
 **search** | **str**| Matched against the group&#39;s name | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultPriceChangeGroupListItemPublic**](PaginatedResultPriceChangeGroupListItemPublic.md)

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

# **get_special_termination_right_service**
> SpecialTerminationRightPublic get_special_termination_right_service(right_id)

Get Special Termination Right

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.special_termination_right_public import SpecialTerminationRightPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    right_id = 'right_id_example' # str | 

    try:
        # Get Special Termination Right
        api_response = api_instance.get_special_termination_right_service(right_id)
        print("The response of PriceChangesApi->get_special_termination_right_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_special_termination_right_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **right_id** | **str**|  | 

### Return type

[**SpecialTerminationRightPublic**](SpecialTerminationRightPublic.md)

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

# **get_special_termination_rights_service**
> PaginatedResultSpecialTerminationRightPublic get_special_termination_rights_service(group_id, offset=offset, limit=limit)

Get Special Termination Rights

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_special_termination_right_public import PaginatedResultSpecialTerminationRightPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Special Termination Rights
        api_response = api_instance.get_special_termination_rights_service(group_id, offset=offset, limit=limit)
        print("The response of PriceChangesApi->get_special_termination_rights_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->get_special_termination_rights_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultSpecialTerminationRightPublic**](PaginatedResultSpecialTerminationRightPublic.md)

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

# **publish_price_change_group_service**
> PriceChangeGroupPublic publish_price_change_group_service(group_id)

Publish Price Change Group

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.price_change_group_public import PriceChangeGroupPublic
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 

    try:
        # Publish Price Change Group
        api_response = api_instance.publish_price_change_group_service(group_id)
        print("The response of PriceChangesApi->publish_price_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->publish_price_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 

### Return type

[**PriceChangeGroupPublic**](PriceChangeGroupPublic.md)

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

# **submit_price_change_consent_service**
> PriceChangeConsentPublic submit_price_change_consent_service(customer_id, price_change_consent_submit)

Submit Price Change Consent

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.price_change_consent_public import PriceChangeConsentPublic
from tiru_pay_service_api.models.price_change_consent_submit import PriceChangeConsentSubmit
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    customer_id = 'customer_id_example' # str | 
    price_change_consent_submit = tiru_pay_service_api.PriceChangeConsentSubmit() # PriceChangeConsentSubmit | 

    try:
        # Submit Price Change Consent
        api_response = api_instance.submit_price_change_consent_service(customer_id, price_change_consent_submit)
        print("The response of PriceChangesApi->submit_price_change_consent_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->submit_price_change_consent_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **price_change_consent_submit** | [**PriceChangeConsentSubmit**](PriceChangeConsentSubmit.md)|  | 

### Return type

[**PriceChangeConsentPublic**](PriceChangeConsentPublic.md)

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

# **update_price_change_group_service**
> PriceChangeGroupPublic update_price_change_group_service(group_id, price_change_group_update)

Update Price Change Group

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.price_change_group_public import PriceChangeGroupPublic
from tiru_pay_service_api.models.price_change_group_update import PriceChangeGroupUpdate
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
    api_instance = tiru_pay_service_api.PriceChangesApi(api_client)
    group_id = 'group_id_example' # str | 
    price_change_group_update = tiru_pay_service_api.PriceChangeGroupUpdate() # PriceChangeGroupUpdate | 

    try:
        # Update Price Change Group
        api_response = api_instance.update_price_change_group_service(group_id, price_change_group_update)
        print("The response of PriceChangesApi->update_price_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PriceChangesApi->update_price_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 
 **price_change_group_update** | [**PriceChangeGroupUpdate**](PriceChangeGroupUpdate.md)|  | 

### Return type

[**PriceChangeGroupPublic**](PriceChangeGroupPublic.md)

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

