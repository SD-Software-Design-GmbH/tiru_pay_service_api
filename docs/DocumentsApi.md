# tiru_pay_service_api.DocumentsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_document_version_service**](DocumentsApi.md#accept_document_version_service) | **POST** /documents/customers/{customer_id}/acceptances | Accept Document Version
[**get_current_document_version_service**](DocumentsApi.md#get_current_document_version_service) | **GET** /documents/{document_id}/versions/current | Get Current Document Version
[**get_document_service**](DocumentsApi.md#get_document_service) | **GET** /documents/{document_id} | Get Document
[**get_document_version_service**](DocumentsApi.md#get_document_version_service) | **GET** /documents/{document_id}/versions/{version_id} | Get Document Version
[**get_pending_document_acceptances_service**](DocumentsApi.md#get_pending_document_acceptances_service) | **GET** /documents/customers/{customer_id}/pending | Get Pending Document Acceptances
[**list_document_acceptances_service**](DocumentsApi.md#list_document_acceptances_service) | **GET** /documents/customers/{customer_id}/acceptances | List Document Acceptances For Customer
[**list_document_versions_service**](DocumentsApi.md#list_document_versions_service) | **GET** /documents/{document_id}/versions | List Document Versions
[**list_documents_service**](DocumentsApi.md#list_documents_service) | **GET** /documents/ | List Documents


# **accept_document_version_service**
> DocumentAcceptancePublic accept_document_version_service(customer_id, document_acceptance_create)

Accept Document Version

Record that a customer has accepted a specific document version.

Users may only accept on behalf of customers they have access to.
Services and admins may only accept for customers within their scope.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.document_acceptance_create import DocumentAcceptanceCreate
from tiru_pay_service_api.models.document_acceptance_public import DocumentAcceptancePublic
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    customer_id = 'customer_id_example' # str | 
    document_acceptance_create = tiru_pay_service_api.DocumentAcceptanceCreate() # DocumentAcceptanceCreate | 

    try:
        # Accept Document Version
        api_response = api_instance.accept_document_version_service(customer_id, document_acceptance_create)
        print("The response of DocumentsApi->accept_document_version_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->accept_document_version_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **document_acceptance_create** | [**DocumentAcceptanceCreate**](DocumentAcceptanceCreate.md)|  | 

### Return type

[**DocumentAcceptancePublic**](DocumentAcceptancePublic.md)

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

# **get_current_document_version_service**
> DocumentVersionPublicExtended get_current_document_version_service(document_id, locale=locale)

Get Current Document Version

Return the current published version of a document.

If locale is omitted, falls back to the request's current locale.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.document_version_public_extended import DocumentVersionPublicExtended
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | 
    locale = 'locale_example' # str |  (optional)

    try:
        # Get Current Document Version
        api_response = api_instance.get_current_document_version_service(document_id, locale=locale)
        print("The response of DocumentsApi->get_current_document_version_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->get_current_document_version_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**|  | 
 **locale** | **str**|  | [optional] 

### Return type

[**DocumentVersionPublicExtended**](DocumentVersionPublicExtended.md)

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

# **get_document_service**
> DocumentPublic get_document_service(document_id)

Get Document

Return a single document by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.document_public import DocumentPublic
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | 

    try:
        # Get Document
        api_response = api_instance.get_document_service(document_id)
        print("The response of DocumentsApi->get_document_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->get_document_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**|  | 

### Return type

[**DocumentPublic**](DocumentPublic.md)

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

# **get_document_version_service**
> DocumentVersionPublicExtended get_document_version_service(document_id, version_id)

Get Document Version

Return a single document version by ID.

Users may only retrieve published versions. Services and admins may retrieve
any version within their service scope.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.document_version_public_extended import DocumentVersionPublicExtended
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | 
    version_id = 'version_id_example' # str | 

    try:
        # Get Document Version
        api_response = api_instance.get_document_version_service(document_id, version_id)
        print("The response of DocumentsApi->get_document_version_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->get_document_version_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**|  | 
 **version_id** | **str**|  | 

### Return type

[**DocumentVersionPublicExtended**](DocumentVersionPublicExtended.md)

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

# **get_pending_document_acceptances_service**
> List[DocumentVersionPublicExtended] get_pending_document_acceptances_service(customer_id, article_ids=article_ids, article_extension_ids=article_extension_ids, balance_type_ids=balance_type_ids, document_ids=document_ids, required_only=required_only, purchase_context=purchase_context)

Get Pending Document Acceptances

Get pending document acceptances for a customer.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.document_version_public_extended import DocumentVersionPublicExtended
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    customer_id = 'customer_id_example' # str | 
    article_ids = [] # List[Optional[str]] |  (optional) (default to [])
    article_extension_ids = [] # List[Optional[str]] |  (optional) (default to [])
    balance_type_ids = [] # List[Optional[str]] |  (optional) (default to [])
    document_ids = [] # List[Optional[str]] |  (optional) (default to [])
    required_only = False # bool |  (optional) (default to False)
    purchase_context = False # bool | Set when checking pending acceptances for an actual purchase (e.g. checkout). Versions with reaccept_on_purchase=True are then always returned regardless of prior acceptance. Leave False for general pending-documents display outside of a purchase. (optional) (default to False)

    try:
        # Get Pending Document Acceptances
        api_response = api_instance.get_pending_document_acceptances_service(customer_id, article_ids=article_ids, article_extension_ids=article_extension_ids, balance_type_ids=balance_type_ids, document_ids=document_ids, required_only=required_only, purchase_context=purchase_context)
        print("The response of DocumentsApi->get_pending_document_acceptances_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->get_pending_document_acceptances_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **article_ids** | [**List[Optional[str]]**](str.md)|  | [optional] [default to []]
 **article_extension_ids** | [**List[Optional[str]]**](str.md)|  | [optional] [default to []]
 **balance_type_ids** | [**List[Optional[str]]**](str.md)|  | [optional] [default to []]
 **document_ids** | [**List[Optional[str]]**](str.md)|  | [optional] [default to []]
 **required_only** | **bool**|  | [optional] [default to False]
 **purchase_context** | **bool**| Set when checking pending acceptances for an actual purchase (e.g. checkout). Versions with reaccept_on_purchase&#x3D;True are then always returned regardless of prior acceptance. Leave False for general pending-documents display outside of a purchase. | [optional] [default to False]

### Return type

[**List[DocumentVersionPublicExtended]**](DocumentVersionPublicExtended.md)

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

# **list_document_acceptances_service**
> PaginatedResultDocumentAcceptancePublicExtended list_document_acceptances_service(customer_id, document_id=document_id, limit=limit, offset=offset)

List Document Acceptances For Customer

List all document acceptances for a customer.

Users may only list acceptances for customers they have access to.
Services and admins may only list acceptances for customers within their scope.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_document_acceptance_public_extended import PaginatedResultDocumentAcceptancePublicExtended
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    customer_id = 'customer_id_example' # str | 
    document_id = 'document_id_example' # str | Document ID to filter for (optional)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Document Acceptances For Customer
        api_response = api_instance.list_document_acceptances_service(customer_id, document_id=document_id, limit=limit, offset=offset)
        print("The response of DocumentsApi->list_document_acceptances_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->list_document_acceptances_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **document_id** | **str**| Document ID to filter for | [optional] 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**PaginatedResultDocumentAcceptancePublicExtended**](PaginatedResultDocumentAcceptancePublicExtended.md)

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

# **list_document_versions_service**
> PaginatedResultDocumentVersionPublic list_document_versions_service(document_id, status=status, locale=locale, search=search, limit=limit, offset=offset)

List Document Versions

List document versions.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_document_version_public import PaginatedResultDocumentVersionPublic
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | 
    status = tiru_pay_service_api.DocumentVersionStatus() # DocumentVersionStatus |  (optional)
    locale = 'locale_example' # str |  (optional)
    search = 'search_example' # str |  (optional)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Document Versions
        api_response = api_instance.list_document_versions_service(document_id, status=status, locale=locale, search=search, limit=limit, offset=offset)
        print("The response of DocumentsApi->list_document_versions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->list_document_versions_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**|  | 
 **status** | [**DocumentVersionStatus**](.md)|  | [optional] 
 **locale** | **str**|  | [optional] 
 **search** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**PaginatedResultDocumentVersionPublic**](PaginatedResultDocumentVersionPublic.md)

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

# **list_documents_service**
> PaginatedResultDocumentPublic list_documents_service(doc_type=doc_type, service_id=service_id, include_global=include_global, search=search, limit=limit, offset=offset)

List Documents

List documents.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_document_public import PaginatedResultDocumentPublic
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
    api_instance = tiru_pay_service_api.DocumentsApi(api_client)
    doc_type = tiru_pay_service_api.DocumentType() # DocumentType |  (optional)
    service_id = 'service_id_example' # str |  (optional)
    include_global = True # bool |  (optional) (default to True)
    search = 'search_example' # str |  (optional)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Documents
        api_response = api_instance.list_documents_service(doc_type=doc_type, service_id=service_id, include_global=include_global, search=search, limit=limit, offset=offset)
        print("The response of DocumentsApi->list_documents_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->list_documents_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **doc_type** | [**DocumentType**](.md)|  | [optional] 
 **service_id** | **str**|  | [optional] 
 **include_global** | **bool**|  | [optional] [default to True]
 **search** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**PaginatedResultDocumentPublic**](PaginatedResultDocumentPublic.md)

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

