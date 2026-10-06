# tiru_pay_service_api.ArticleChangesApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_article_change_group_service**](ArticleChangesApi.md#cancel_article_change_group_service) | **POST** /article-changes/groups/{group_id}/cancel | Cancel Article Change Group
[**create_article_change_group_service**](ArticleChangesApi.md#create_article_change_group_service) | **POST** /article-changes/groups | Create Article Change Group
[**create_article_change_termination_right_service**](ArticleChangesApi.md#create_article_change_termination_right_service) | **POST** /article-changes/groups/{group_id}/termination-rights | Create Special Termination Right
[**delete_article_change_termination_right_service**](ArticleChangesApi.md#delete_article_change_termination_right_service) | **DELETE** /article-changes/termination-rights/{right_id} | Delete Special Termination Right
[**exercise_article_change_termination_right_service**](ArticleChangesApi.md#exercise_article_change_termination_right_service) | **POST** /article-changes/customers/{customer_id}/exercise-termination | Exercise Special Termination Right
[**get_article_change_consents_service**](ArticleChangesApi.md#get_article_change_consents_service) | **GET** /article-changes/consents | Get Article Change Consents
[**get_article_change_group_service**](ArticleChangesApi.md#get_article_change_group_service) | **GET** /article-changes/groups/{group_id} | Get Article Change Group
[**get_article_change_groups_service**](ArticleChangesApi.md#get_article_change_groups_service) | **GET** /article-changes/groups | Get Article Change Groups
[**get_article_change_termination_right_service**](ArticleChangesApi.md#get_article_change_termination_right_service) | **GET** /article-changes/termination-rights/{right_id} | Get Special Termination Right
[**get_article_change_termination_rights_service**](ArticleChangesApi.md#get_article_change_termination_rights_service) | **GET** /article-changes/groups/{group_id}/termination-rights | Get Special Termination Rights
[**get_pending_article_changes_customer_service**](ArticleChangesApi.md#get_pending_article_changes_customer_service) | **GET** /article-changes/customers/{customer_id}/pending | Get Pending Article Changes For Customer
[**publish_article_change_group_service**](ArticleChangesApi.md#publish_article_change_group_service) | **POST** /article-changes/groups/{group_id}/publish | Publish Article Change Group
[**submit_article_change_consent_service**](ArticleChangesApi.md#submit_article_change_consent_service) | **POST** /article-changes/customers/{customer_id}/consent | Submit Article Change Consent
[**update_article_change_group_service**](ArticleChangesApi.md#update_article_change_group_service) | **PATCH** /article-changes/groups/{group_id} | Update Article Change Group


# **cancel_article_change_group_service**
> ArticleChangeGroupPublic cancel_article_change_group_service(group_id)

Cancel Article Change Group

Cancel an article change group.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_change_group_public import ArticleChangeGroupPublic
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    group_id = 'group_id_example' # str | 

    try:
        # Cancel Article Change Group
        api_response = api_instance.cancel_article_change_group_service(group_id)
        print("The response of ArticleChangesApi->cancel_article_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->cancel_article_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 

### Return type

[**ArticleChangeGroupPublic**](ArticleChangeGroupPublic.md)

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

# **create_article_change_group_service**
> ArticleChangeGroupPublic create_article_change_group_service(service_id, article_change_group_create)

Create Article Change Group

Create a new article change group.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_change_group_create import ArticleChangeGroupCreate
from tiru_pay_service_api.models.article_change_group_public import ArticleChangeGroupPublic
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    service_id = 'service_id_example' # str | Service ID to create the group for
    article_change_group_create = tiru_pay_service_api.ArticleChangeGroupCreate() # ArticleChangeGroupCreate | 

    try:
        # Create Article Change Group
        api_response = api_instance.create_article_change_group_service(service_id, article_change_group_create)
        print("The response of ArticleChangesApi->create_article_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->create_article_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**| Service ID to create the group for | 
 **article_change_group_create** | [**ArticleChangeGroupCreate**](ArticleChangeGroupCreate.md)|  | 

### Return type

[**ArticleChangeGroupPublic**](ArticleChangeGroupPublic.md)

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

# **create_article_change_termination_right_service**
> SpecialTerminationRightPublic create_article_change_termination_right_service(group_id, special_termination_right_create)

Create Special Termination Right

Create a special termination right.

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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    group_id = 'group_id_example' # str | 
    special_termination_right_create = tiru_pay_service_api.SpecialTerminationRightCreate() # SpecialTerminationRightCreate | 

    try:
        # Create Special Termination Right
        api_response = api_instance.create_article_change_termination_right_service(group_id, special_termination_right_create)
        print("The response of ArticleChangesApi->create_article_change_termination_right_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->create_article_change_termination_right_service: %s\n" % e)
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

# **delete_article_change_termination_right_service**
> delete_article_change_termination_right_service(right_id)

Delete Special Termination Right

Delete a special termination right by ID.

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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    right_id = 'right_id_example' # str | 

    try:
        # Delete Special Termination Right
        api_instance.delete_article_change_termination_right_service(right_id)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->delete_article_change_termination_right_service: %s\n" % e)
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

# **exercise_article_change_termination_right_service**
> ExerciseArticleChangeTerminationRightResponse exercise_article_change_termination_right_service(customer_id, exercise_article_change_termination_right_request)

Exercise Special Termination Right

Exercise a special termination right for a customer.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.exercise_article_change_termination_right_request import ExerciseArticleChangeTerminationRightRequest
from tiru_pay_service_api.models.exercise_article_change_termination_right_response import ExerciseArticleChangeTerminationRightResponse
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    customer_id = 'customer_id_example' # str | 
    exercise_article_change_termination_right_request = tiru_pay_service_api.ExerciseArticleChangeTerminationRightRequest() # ExerciseArticleChangeTerminationRightRequest | 

    try:
        # Exercise Special Termination Right
        api_response = api_instance.exercise_article_change_termination_right_service(customer_id, exercise_article_change_termination_right_request)
        print("The response of ArticleChangesApi->exercise_article_change_termination_right_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->exercise_article_change_termination_right_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **exercise_article_change_termination_right_request** | [**ExerciseArticleChangeTerminationRightRequest**](ExerciseArticleChangeTerminationRightRequest.md)|  | 

### Return type

[**ExerciseArticleChangeTerminationRightResponse**](ExerciseArticleChangeTerminationRightResponse.md)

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

# **get_article_change_consents_service**
> PaginatedResultArticleChangeConsentPublic get_article_change_consents_service(service_ids=service_ids, group_id=group_id, status=status, search=search, offset=offset, limit=limit)

Get Article Change Consents

Get article change consents for services, optionally filtered by service IDs,
group ID, and consent status.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_change_consent_public import PaginatedResultArticleChangeConsentPublic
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    service_ids = [] # List[Optional[str]] | Filter by service IDs (optional) (default to [])
    group_id = 'group_id_example' # str | Filter by article change group ID (optional)
    status = tiru_pay_service_api.ArticleChangeConsentStatus() # ArticleChangeConsentStatus | Filter by consent status (optional)
    search = 'search_example' # str | Search string matched against ID fields and timestamps (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Article Change Consents
        api_response = api_instance.get_article_change_consents_service(service_ids=service_ids, group_id=group_id, status=status, search=search, offset=offset, limit=limit)
        print("The response of ArticleChangesApi->get_article_change_consents_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->get_article_change_consents_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[Optional[str]]**](str.md)| Filter by service IDs | [optional] [default to []]
 **group_id** | **str**| Filter by article change group ID | [optional] 
 **status** | [**ArticleChangeConsentStatus**](.md)| Filter by consent status | [optional] 
 **search** | **str**| Search string matched against ID fields and timestamps | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultArticleChangeConsentPublic**](PaginatedResultArticleChangeConsentPublic.md)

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

# **get_article_change_group_service**
> ArticleChangeGroupPublic get_article_change_group_service(group_id)

Get Article Change Group

Get a specific article change group by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_change_group_public import ArticleChangeGroupPublic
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    group_id = 'group_id_example' # str | 

    try:
        # Get Article Change Group
        api_response = api_instance.get_article_change_group_service(group_id)
        print("The response of ArticleChangesApi->get_article_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->get_article_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 

### Return type

[**ArticleChangeGroupPublic**](ArticleChangeGroupPublic.md)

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

# **get_article_change_groups_service**
> PaginatedResultArticleChangeGroupPublicLite get_article_change_groups_service(service_id, active_only=active_only, offset=offset, limit=limit)

Get Article Change Groups

Get a list of article change groups for a service.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_change_group_public_lite import PaginatedResultArticleChangeGroupPublicLite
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    service_id = 'service_id_example' # str | Service ID
    active_only = False # bool | Only return active groups (optional) (default to False)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Article Change Groups
        api_response = api_instance.get_article_change_groups_service(service_id, active_only=active_only, offset=offset, limit=limit)
        print("The response of ArticleChangesApi->get_article_change_groups_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->get_article_change_groups_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**| Service ID | 
 **active_only** | **bool**| Only return active groups | [optional] [default to False]
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultArticleChangeGroupPublicLite**](PaginatedResultArticleChangeGroupPublicLite.md)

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

# **get_article_change_termination_right_service**
> SpecialTerminationRightPublic get_article_change_termination_right_service(right_id)

Get Special Termination Right

Get a special termination right by ID.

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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    right_id = 'right_id_example' # str | 

    try:
        # Get Special Termination Right
        api_response = api_instance.get_article_change_termination_right_service(right_id)
        print("The response of ArticleChangesApi->get_article_change_termination_right_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->get_article_change_termination_right_service: %s\n" % e)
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

# **get_article_change_termination_rights_service**
> PaginatedResultSpecialTerminationRightPublic get_article_change_termination_rights_service(group_id, offset=offset, limit=limit)

Get Special Termination Rights

List special termination rights for an article change group.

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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    group_id = 'group_id_example' # str | 
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Special Termination Rights
        api_response = api_instance.get_article_change_termination_rights_service(group_id, offset=offset, limit=limit)
        print("The response of ArticleChangesApi->get_article_change_termination_rights_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->get_article_change_termination_rights_service: %s\n" % e)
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

# **get_pending_article_changes_customer_service**
> List[PendingArticleChangePublic] get_pending_article_changes_customer_service(customer_id)

Get Pending Article Changes For Customer

Get pending article changes for a customer.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.pending_article_change_public import PendingArticleChangePublic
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Get Pending Article Changes For Customer
        api_response = api_instance.get_pending_article_changes_customer_service(customer_id)
        print("The response of ArticleChangesApi->get_pending_article_changes_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->get_pending_article_changes_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 

### Return type

[**List[PendingArticleChangePublic]**](PendingArticleChangePublic.md)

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

# **publish_article_change_group_service**
> ArticleChangeGroupPublic publish_article_change_group_service(group_id)

Publish Article Change Group

Publish an article change group.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_change_group_public import ArticleChangeGroupPublic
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    group_id = 'group_id_example' # str | 

    try:
        # Publish Article Change Group
        api_response = api_instance.publish_article_change_group_service(group_id)
        print("The response of ArticleChangesApi->publish_article_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->publish_article_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 

### Return type

[**ArticleChangeGroupPublic**](ArticleChangeGroupPublic.md)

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

# **submit_article_change_consent_service**
> ArticleChangeConsentPublic submit_article_change_consent_service(customer_id, article_change_consent_submit)

Submit Article Change Consent

Submit consent for an article change group for a customer.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_change_consent_public import ArticleChangeConsentPublic
from tiru_pay_service_api.models.article_change_consent_submit import ArticleChangeConsentSubmit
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    customer_id = 'customer_id_example' # str | 
    article_change_consent_submit = tiru_pay_service_api.ArticleChangeConsentSubmit() # ArticleChangeConsentSubmit | 

    try:
        # Submit Article Change Consent
        api_response = api_instance.submit_article_change_consent_service(customer_id, article_change_consent_submit)
        print("The response of ArticleChangesApi->submit_article_change_consent_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->submit_article_change_consent_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **article_change_consent_submit** | [**ArticleChangeConsentSubmit**](ArticleChangeConsentSubmit.md)|  | 

### Return type

[**ArticleChangeConsentPublic**](ArticleChangeConsentPublic.md)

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

# **update_article_change_group_service**
> ArticleChangeGroupPublic update_article_change_group_service(group_id, article_change_group_update)

Update Article Change Group

Update an article change group.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_change_group_public import ArticleChangeGroupPublic
from tiru_pay_service_api.models.article_change_group_update import ArticleChangeGroupUpdate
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
    api_instance = tiru_pay_service_api.ArticleChangesApi(api_client)
    group_id = 'group_id_example' # str | 
    article_change_group_update = tiru_pay_service_api.ArticleChangeGroupUpdate() # ArticleChangeGroupUpdate | 

    try:
        # Update Article Change Group
        api_response = api_instance.update_article_change_group_service(group_id, article_change_group_update)
        print("The response of ArticleChangesApi->update_article_change_group_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleChangesApi->update_article_change_group_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**|  | 
 **article_change_group_update** | [**ArticleChangeGroupUpdate**](ArticleChangeGroupUpdate.md)|  | 

### Return type

[**ArticleChangeGroupPublic**](ArticleChangeGroupPublic.md)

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

