# tiru_pay_service_api.ArticleDocumentsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_article_document_link_service**](ArticleDocumentsApi.md#create_article_document_link_service) | **POST** /article-documents/{article_document_id}/links | Link Article Document To An Article
[**create_article_document_service**](ArticleDocumentsApi.md#create_article_document_service) | **POST** /article-documents/ | Create Article Document
[**create_article_document_version_service**](ArticleDocumentsApi.md#create_article_document_version_service) | **POST** /article-documents/{article_document_id}/versions | Create Article Document Version
[**delete_article_document_link_service**](ArticleDocumentsApi.md#delete_article_document_link_service) | **DELETE** /article-documents/links/{link_id} | Delete Article Document Link
[**get_article_document_service**](ArticleDocumentsApi.md#get_article_document_service) | **GET** /article-documents/{article_document_id} | Get Article Document
[**get_article_document_version_service**](ArticleDocumentsApi.md#get_article_document_version_service) | **GET** /article-documents/{article_document_id}/versions/{version_id} | Get Article Document Version
[**get_current_article_document_version_service**](ArticleDocumentsApi.md#get_current_article_document_version_service) | **GET** /article-documents/{article_document_id}/versions/current | Get Current Article Document Version
[**list_article_document_links_service**](ArticleDocumentsApi.md#list_article_document_links_service) | **GET** /article-documents/{article_document_id}/links | List Article Document Links
[**list_article_document_versions_service**](ArticleDocumentsApi.md#list_article_document_versions_service) | **GET** /article-documents/{article_document_id}/versions | List Article Document Versions
[**list_article_documents_service**](ArticleDocumentsApi.md#list_article_documents_service) | **GET** /article-documents/ | List Article Documents
[**list_customer_document_grants_service**](ArticleDocumentsApi.md#list_customer_document_grants_service) | **GET** /article-documents/customers/{customer_id}/grants | List Document Grants For Customer
[**update_article_document_service**](ArticleDocumentsApi.md#update_article_document_service) | **PATCH** /article-documents/{article_document_id} | Update Article Document


# **create_article_document_link_service**
> ArticleDocumentLinkPublic create_article_document_link_service(article_document_id, article_document_link_create)

Link Article Document To An Article

Link an article document to an article or article extension, unlocking it on purchase.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_document_link_create import ArticleDocumentLinkCreate
from tiru_pay_service_api.models.article_document_link_public import ArticleDocumentLinkPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 
    article_document_link_create = tiru_pay_service_api.ArticleDocumentLinkCreate() # ArticleDocumentLinkCreate | 

    try:
        # Link Article Document To An Article
        api_response = api_instance.create_article_document_link_service(article_document_id, article_document_link_create)
        print("The response of ArticleDocumentsApi->create_article_document_link_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->create_article_document_link_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 
 **article_document_link_create** | [**ArticleDocumentLinkCreate**](ArticleDocumentLinkCreate.md)|  | 

### Return type

[**ArticleDocumentLinkPublic**](ArticleDocumentLinkPublic.md)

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

# **create_article_document_service**
> ArticleDocumentPublic create_article_document_service(article_document_create)

Create Article Document

Create a new article document.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_document_create import ArticleDocumentCreate
from tiru_pay_service_api.models.article_document_public import ArticleDocumentPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_create = tiru_pay_service_api.ArticleDocumentCreate() # ArticleDocumentCreate | 

    try:
        # Create Article Document
        api_response = api_instance.create_article_document_service(article_document_create)
        print("The response of ArticleDocumentsApi->create_article_document_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->create_article_document_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_create** | [**ArticleDocumentCreate**](ArticleDocumentCreate.md)|  | 

### Return type

[**ArticleDocumentPublic**](ArticleDocumentPublic.md)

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

# **create_article_document_version_service**
> ArticleDocumentVersionPublic create_article_document_version_service(article_document_id, article_document_version_create)

Create Article Document Version

Create a new version for the given article document.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_document_version_create import ArticleDocumentVersionCreate
from tiru_pay_service_api.models.article_document_version_public import ArticleDocumentVersionPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 
    article_document_version_create = tiru_pay_service_api.ArticleDocumentVersionCreate() # ArticleDocumentVersionCreate | 

    try:
        # Create Article Document Version
        api_response = api_instance.create_article_document_version_service(article_document_id, article_document_version_create)
        print("The response of ArticleDocumentsApi->create_article_document_version_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->create_article_document_version_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 
 **article_document_version_create** | [**ArticleDocumentVersionCreate**](ArticleDocumentVersionCreate.md)|  | 

### Return type

[**ArticleDocumentVersionPublic**](ArticleDocumentVersionPublic.md)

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

# **delete_article_document_link_service**
> delete_article_document_link_service(link_id)

Delete Article Document Link

Delete an article document link.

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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    link_id = 'link_id_example' # str | 

    try:
        # Delete Article Document Link
        api_instance.delete_article_document_link_service(link_id)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->delete_article_document_link_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **link_id** | **str**|  | 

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

# **get_article_document_service**
> ArticleDocumentPublic get_article_document_service(article_document_id)

Get Article Document

Return a single article document by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_document_public import ArticleDocumentPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 

    try:
        # Get Article Document
        api_response = api_instance.get_article_document_service(article_document_id)
        print("The response of ArticleDocumentsApi->get_article_document_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->get_article_document_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 

### Return type

[**ArticleDocumentPublic**](ArticleDocumentPublic.md)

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

# **get_article_document_version_service**
> ArticleDocumentVersionPublic get_article_document_version_service(article_document_id, version_id)

Get Article Document Version

Return a single article document version by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_document_version_public import ArticleDocumentVersionPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 
    version_id = 'version_id_example' # str | 

    try:
        # Get Article Document Version
        api_response = api_instance.get_article_document_version_service(article_document_id, version_id)
        print("The response of ArticleDocumentsApi->get_article_document_version_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->get_article_document_version_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 
 **version_id** | **str**|  | 

### Return type

[**ArticleDocumentVersionPublic**](ArticleDocumentVersionPublic.md)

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

# **get_current_article_document_version_service**
> ArticleDocumentVersionPublic get_current_article_document_version_service(article_document_id)

Get Current Article Document Version

Return the current version of an article document.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_document_version_public import ArticleDocumentVersionPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 

    try:
        # Get Current Article Document Version
        api_response = api_instance.get_current_article_document_version_service(article_document_id)
        print("The response of ArticleDocumentsApi->get_current_article_document_version_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->get_current_article_document_version_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 

### Return type

[**ArticleDocumentVersionPublic**](ArticleDocumentVersionPublic.md)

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

# **list_article_document_links_service**
> PaginatedResultArticleDocumentLinkPublic list_article_document_links_service(article_document_id, limit=limit, offset=offset)

List Article Document Links

List the articles/extensions that unlock the given article document.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_document_link_public import PaginatedResultArticleDocumentLinkPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Article Document Links
        api_response = api_instance.list_article_document_links_service(article_document_id, limit=limit, offset=offset)
        print("The response of ArticleDocumentsApi->list_article_document_links_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->list_article_document_links_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**PaginatedResultArticleDocumentLinkPublic**](PaginatedResultArticleDocumentLinkPublic.md)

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

# **list_article_document_versions_service**
> PaginatedResultArticleDocumentVersionPublic list_article_document_versions_service(article_document_id, limit=limit, offset=offset)

List Article Document Versions

List versions of an article document.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_document_version_public import PaginatedResultArticleDocumentVersionPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Article Document Versions
        api_response = api_instance.list_article_document_versions_service(article_document_id, limit=limit, offset=offset)
        print("The response of ArticleDocumentsApi->list_article_document_versions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->list_article_document_versions_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**PaginatedResultArticleDocumentVersionPublic**](PaginatedResultArticleDocumentVersionPublic.md)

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

# **list_article_documents_service**
> PaginatedResultArticleDocumentPublic list_article_documents_service(service_ids=service_ids, search=search, limit=limit, offset=offset)

List Article Documents

List article documents.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_document_public import PaginatedResultArticleDocumentPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    search = 'search_example' # str |  (optional)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Article Documents
        api_response = api_instance.list_article_documents_service(service_ids=service_ids, search=search, limit=limit, offset=offset)
        print("The response of ArticleDocumentsApi->list_article_documents_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->list_article_documents_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**PaginatedResultArticleDocumentPublic**](PaginatedResultArticleDocumentPublic.md)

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

# **list_customer_document_grants_service**
> PaginatedResultCustomerDocumentGrantPublic list_customer_document_grants_service(customer_id, limit=limit, offset=offset)

List Document Grants For Customer

List a customer's article document grants (their unlocked downloads).

Users may only list grants for customers they have access to.
Services and admins may only list grants for customers within their scope.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_customer_document_grant_public import PaginatedResultCustomerDocumentGrantPublic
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    customer_id = 'customer_id_example' # str | 
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Document Grants For Customer
        api_response = api_instance.list_customer_document_grants_service(customer_id, limit=limit, offset=offset)
        print("The response of ArticleDocumentsApi->list_customer_document_grants_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->list_customer_document_grants_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**PaginatedResultCustomerDocumentGrantPublic**](PaginatedResultCustomerDocumentGrantPublic.md)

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

# **update_article_document_service**
> ArticleDocumentPublic update_article_document_service(article_document_id, article_document_update)

Update Article Document

Update an article document.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_document_public import ArticleDocumentPublic
from tiru_pay_service_api.models.article_document_update import ArticleDocumentUpdate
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
    api_instance = tiru_pay_service_api.ArticleDocumentsApi(api_client)
    article_document_id = 'article_document_id_example' # str | 
    article_document_update = tiru_pay_service_api.ArticleDocumentUpdate() # ArticleDocumentUpdate | 

    try:
        # Update Article Document
        api_response = api_instance.update_article_document_service(article_document_id, article_document_update)
        print("The response of ArticleDocumentsApi->update_article_document_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticleDocumentsApi->update_article_document_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_document_id** | **str**|  | 
 **article_document_update** | [**ArticleDocumentUpdate**](ArticleDocumentUpdate.md)|  | 

### Return type

[**ArticleDocumentPublic**](ArticleDocumentPublic.md)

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

