# tiru_pay_service_api.ArticlesApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_article_category_service**](ArticlesApi.md#create_article_category_service) | **POST** /articles/categories | Create Article Category
[**create_article_extension_service**](ArticlesApi.md#create_article_extension_service) | **POST** /articles/extensions | Create Article Extension
[**create_article_service**](ArticlesApi.md#create_article_service) | **POST** /articles/articles | Create Article
[**delete_article_category_service**](ArticlesApi.md#delete_article_category_service) | **DELETE** /articles/categories/{category_id} | Delete Article Category
[**delete_article_extension_service**](ArticlesApi.md#delete_article_extension_service) | **DELETE** /articles/extensions/{extension_id} | Delete Article Extension
[**delete_article_service**](ArticlesApi.md#delete_article_service) | **DELETE** /articles/articles/{article_id} | Delete Article
[**get_article_balance_topup_service**](ArticlesApi.md#get_article_balance_topup_service) | **GET** /articles/balance-topups/{topup_id} | Get Article Balance Topup By Id
[**get_article_balance_topups_service**](ArticlesApi.md#get_article_balance_topups_service) | **GET** /articles/balance-topups | Get Article Balance Topups
[**get_article_categories_service**](ArticlesApi.md#get_article_categories_service) | **GET** /articles/categories | Get Article Categories
[**get_article_category_service**](ArticlesApi.md#get_article_category_service) | **GET** /articles/categories/{category_id} | Get Article Category By Id (Service)
[**get_article_extension_service**](ArticlesApi.md#get_article_extension_service) | **GET** /articles/extensions/{extension_id} | Get Article Extension By Id
[**get_article_extensions_service**](ArticlesApi.md#get_article_extensions_service) | **GET** /articles/extensions | Get Article Extensions
[**get_article_service**](ArticlesApi.md#get_article_service) | **GET** /articles/articles/{article_id} | Get Article By Id
[**get_articles_service**](ArticlesApi.md#get_articles_service) | **GET** /articles/articles | Get Articles
[**get_catalog_items_service**](ArticlesApi.md#get_catalog_items_service) | **GET** /articles/catalog | Get Catalog Items
[**update_article_category_service**](ArticlesApi.md#update_article_category_service) | **PATCH** /articles/categories/{category_id} | Update Article Category
[**update_article_extension_service**](ArticlesApi.md#update_article_extension_service) | **PATCH** /articles/extensions/{extension_id} | Update Article Extension
[**update_article_service**](ArticlesApi.md#update_article_service) | **PATCH** /articles/articles/{article_id} | Update Article


# **create_article_category_service**
> ArticleCategoryPublic create_article_category_service(article_category_create)

Create Article Category

Create a new article category.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_category_create import ArticleCategoryCreate
from tiru_pay_service_api.models.article_category_public import ArticleCategoryPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    article_category_create = tiru_pay_service_api.ArticleCategoryCreate() # ArticleCategoryCreate | 

    try:
        # Create Article Category
        api_response = api_instance.create_article_category_service(article_category_create)
        print("The response of ArticlesApi->create_article_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->create_article_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_category_create** | [**ArticleCategoryCreate**](ArticleCategoryCreate.md)|  | 

### Return type

[**ArticleCategoryPublic**](ArticleCategoryPublic.md)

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

# **create_article_extension_service**
> ArticleExtensionPublic create_article_extension_service(article_extension_create)

Create Article Extension

Create a new article extension.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_extension_create import ArticleExtensionCreate
from tiru_pay_service_api.models.article_extension_public import ArticleExtensionPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    article_extension_create = tiru_pay_service_api.ArticleExtensionCreate() # ArticleExtensionCreate | 

    try:
        # Create Article Extension
        api_response = api_instance.create_article_extension_service(article_extension_create)
        print("The response of ArticlesApi->create_article_extension_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->create_article_extension_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_extension_create** | [**ArticleExtensionCreate**](ArticleExtensionCreate.md)|  | 

### Return type

[**ArticleExtensionPublic**](ArticleExtensionPublic.md)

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

# **create_article_service**
> ArticlePublic create_article_service(article_create)

Create Article

Create a new article.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_create import ArticleCreate
from tiru_pay_service_api.models.article_public import ArticlePublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    article_create = tiru_pay_service_api.ArticleCreate() # ArticleCreate | 

    try:
        # Create Article
        api_response = api_instance.create_article_service(article_create)
        print("The response of ArticlesApi->create_article_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->create_article_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_create** | [**ArticleCreate**](ArticleCreate.md)|  | 

### Return type

[**ArticlePublic**](ArticlePublic.md)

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

# **delete_article_category_service**
> delete_article_category_service(category_id)

Delete Article Category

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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    category_id = 'category_id_example' # str | 

    try:
        # Delete Article Category
        api_instance.delete_article_category_service(category_id)
    except Exception as e:
        print("Exception when calling ArticlesApi->delete_article_category_service: %s\n" % e)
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

# **delete_article_extension_service**
> delete_article_extension_service(extension_id)

Delete Article Extension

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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    extension_id = 'extension_id_example' # str | 

    try:
        # Delete Article Extension
        api_instance.delete_article_extension_service(extension_id)
    except Exception as e:
        print("Exception when calling ArticlesApi->delete_article_extension_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **extension_id** | **str**|  | 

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

# **delete_article_service**
> delete_article_service(article_id)

Delete Article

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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    article_id = 'article_id_example' # str | 

    try:
        # Delete Article
        api_instance.delete_article_service(article_id)
    except Exception as e:
        print("Exception when calling ArticlesApi->delete_article_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 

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

# **get_article_balance_topup_service**
> ArticleBalanceTopupPublic get_article_balance_topup_service(topup_id)

Get Article Balance Topup By Id

Get a single article balance topup by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_balance_topup_public import ArticleBalanceTopupPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    topup_id = 'topup_id_example' # str | 

    try:
        # Get Article Balance Topup By Id
        api_response = api_instance.get_article_balance_topup_service(topup_id)
        print("The response of ArticlesApi->get_article_balance_topup_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article_balance_topup_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **topup_id** | **str**|  | 

### Return type

[**ArticleBalanceTopupPublic**](ArticleBalanceTopupPublic.md)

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

# **get_article_balance_topups_service**
> PaginatedResultArticleBalanceTopupPublic get_article_balance_topups_service(service_ids=service_ids, article_id=article_id, article_extension_id=article_extension_id, balance_type_id=balance_type_id, offset=offset, limit=limit)

Get Article Balance Topups

Get a paginated list of article balance topups with optional filters.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_balance_topup_public import PaginatedResultArticleBalanceTopupPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    article_id = 'article_id_example' # str | Filter by article ID (optional)
    article_extension_id = 'article_extension_id_example' # str | Filter by article extension ID (optional)
    balance_type_id = 'balance_type_id_example' # str | Filter by balance type ID (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Article Balance Topups
        api_response = api_instance.get_article_balance_topups_service(service_ids=service_ids, article_id=article_id, article_extension_id=article_extension_id, balance_type_id=balance_type_id, offset=offset, limit=limit)
        print("The response of ArticlesApi->get_article_balance_topups_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article_balance_topups_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **article_id** | **str**| Filter by article ID | [optional] 
 **article_extension_id** | **str**| Filter by article extension ID | [optional] 
 **balance_type_id** | **str**| Filter by balance type ID | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultArticleBalanceTopupPublic**](PaginatedResultArticleBalanceTopupPublic.md)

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

# **get_article_categories_service**
> PaginatedResultArticleCategoryPublic get_article_categories_service(service_ids=service_ids, search=search, offset=offset, limit=limit)

Get Article Categories

Get a paginated list of article categories.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_category_public import PaginatedResultArticleCategoryPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    service_ids = ['service_ids_example'] # List[Optional[str]] |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Maximum number of items to return (optional) (default to 100)

    try:
        # Get Article Categories
        api_response = api_instance.get_article_categories_service(service_ids=service_ids, search=search, offset=offset, limit=limit)
        print("The response of ArticlesApi->get_article_categories_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article_categories_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[Optional[str]]**](str.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Maximum number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResultArticleCategoryPublic**](PaginatedResultArticleCategoryPublic.md)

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

# **get_article_category_service**
> ArticleCategoryPublic get_article_category_service(category_id)

Get Article Category By Id (Service)

Get a single article category by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_category_public import ArticleCategoryPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    category_id = 'category_id_example' # str | 

    try:
        # Get Article Category By Id (Service)
        api_response = api_instance.get_article_category_service(category_id)
        print("The response of ArticlesApi->get_article_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 

### Return type

[**ArticleCategoryPublic**](ArticleCategoryPublic.md)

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

# **get_article_extension_service**
> ArticleExtensionPublic get_article_extension_service(extension_id)

Get Article Extension By Id

Get a single article extension by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_extension_public import ArticleExtensionPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    extension_id = 'extension_id_example' # str | 

    try:
        # Get Article Extension By Id
        api_response = api_instance.get_article_extension_service(extension_id)
        print("The response of ArticlesApi->get_article_extension_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article_extension_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **extension_id** | **str**|  | 

### Return type

[**ArticleExtensionPublic**](ArticleExtensionPublic.md)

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

# **get_article_extensions_service**
> PaginatedResultArticleExtensionPublic get_article_extensions_service(service_ids=service_ids, search=search, article_id=article_id, offset=offset, limit=limit)

Get Article Extensions

Get a paginated list of article extensions.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_extension_public import PaginatedResultArticleExtensionPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    search = 'search_example' # str |  (optional)
    article_id = 'article_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Maximum number of items to return (optional) (default to 100)

    try:
        # Get Article Extensions
        api_response = api_instance.get_article_extensions_service(service_ids=service_ids, search=search, article_id=article_id, offset=offset, limit=limit)
        print("The response of ArticlesApi->get_article_extensions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article_extensions_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **article_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Maximum number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResultArticleExtensionPublic**](PaginatedResultArticleExtensionPublic.md)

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

# **get_article_service**
> ArticlePublic get_article_service(article_id)

Get Article By Id

Get a single article by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_public import ArticlePublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    article_id = 'article_id_example' # str | 

    try:
        # Get Article By Id
        api_response = api_instance.get_article_service(article_id)
        print("The response of ArticlesApi->get_article_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 

### Return type

[**ArticlePublic**](ArticlePublic.md)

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

# **get_articles_service**
> PaginatedResultArticlePublic get_articles_service(service_ids=service_ids, search=search, category_id=category_id, offset=offset, limit=limit, exclude_hidden=exclude_hidden)

Get Articles

Get a paginated list of articles.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_public import PaginatedResultArticlePublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    search = 'search_example' # str |  (optional)
    category_id = 'category_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Maximum number of items to return (optional) (default to 100)
    exclude_hidden = False # bool |  (optional) (default to False)

    try:
        # Get Articles
        api_response = api_instance.get_articles_service(service_ids=service_ids, search=search, category_id=category_id, offset=offset, limit=limit, exclude_hidden=exclude_hidden)
        print("The response of ArticlesApi->get_articles_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_articles_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **category_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Maximum number of items to return | [optional] [default to 100]
 **exclude_hidden** | **bool**|  | [optional] [default to False]

### Return type

[**PaginatedResultArticlePublic**](PaginatedResultArticlePublic.md)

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

# **get_catalog_items_service**
> PaginatedResultCatalogItemPublic get_catalog_items_service(service_ids=service_ids, kinds=kinds, search=search, parent_article_ids=parent_article_ids, category_id=category_id, country_code=country_code, only_available=only_available, exclude_hidden=exclude_hidden, subscription_only=subscription_only, item_ids=item_ids, offset=offset, limit=limit)

Get Catalog Items

Lists articles and article extensions in one list, optionally with their availability and price in a country.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.catalog_item_kind import CatalogItemKind
from tiru_pay_service_api.models.paginated_result_catalog_item_public import PaginatedResultCatalogItemPublic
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    kinds = [tiru_pay_service_api.CatalogItemKind()] # List[CatalogItemKind] | Kinds to include; both when empty (optional)
    search = 'search_example' # str | Search in names and descriptions of articles and extensions (optional)
    parent_article_ids = ['parent_article_ids_example'] # List[str] | Only list extensions of these articles; articles are not affected (optional)
    category_id = 'category_id_example' # str |  (optional)
    country_code = 'country_code_example' # str | Country to resolve availability and price for (optional)
    only_available = False # bool | Only list items available in the given country (optional) (default to False)
    exclude_hidden = False # bool |  (optional) (default to False)
    subscription_only = False # bool | Only list subscription articles and their extensions (optional) (default to False)
    item_ids = ['item_ids_example'] # List[str] | Only list articles and extensions with these ids (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Maximum number of items to return (optional) (default to 100)

    try:
        # Get Catalog Items
        api_response = api_instance.get_catalog_items_service(service_ids=service_ids, kinds=kinds, search=search, parent_article_ids=parent_article_ids, category_id=category_id, country_code=country_code, only_available=only_available, exclude_hidden=exclude_hidden, subscription_only=subscription_only, item_ids=item_ids, offset=offset, limit=limit)
        print("The response of ArticlesApi->get_catalog_items_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_catalog_items_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **kinds** | [**List[CatalogItemKind]**](CatalogItemKind.md)| Kinds to include; both when empty | [optional] 
 **search** | **str**| Search in names and descriptions of articles and extensions | [optional] 
 **parent_article_ids** | [**List[str]**](str.md)| Only list extensions of these articles; articles are not affected | [optional] 
 **category_id** | **str**|  | [optional] 
 **country_code** | **str**| Country to resolve availability and price for | [optional] 
 **only_available** | **bool**| Only list items available in the given country | [optional] [default to False]
 **exclude_hidden** | **bool**|  | [optional] [default to False]
 **subscription_only** | **bool**| Only list subscription articles and their extensions | [optional] [default to False]
 **item_ids** | [**List[str]**](str.md)| Only list articles and extensions with these ids | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Maximum number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResultCatalogItemPublic**](PaginatedResultCatalogItemPublic.md)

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

# **update_article_category_service**
> ArticleCategoryPublic update_article_category_service(category_id, article_category_update)

Update Article Category

Update an article category (admin only).

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_category_public import ArticleCategoryPublic
from tiru_pay_service_api.models.article_category_update import ArticleCategoryUpdate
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    category_id = 'category_id_example' # str | 
    article_category_update = tiru_pay_service_api.ArticleCategoryUpdate() # ArticleCategoryUpdate | 

    try:
        # Update Article Category
        api_response = api_instance.update_article_category_service(category_id, article_category_update)
        print("The response of ArticlesApi->update_article_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->update_article_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 
 **article_category_update** | [**ArticleCategoryUpdate**](ArticleCategoryUpdate.md)|  | 

### Return type

[**ArticleCategoryPublic**](ArticleCategoryPublic.md)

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

# **update_article_extension_service**
> ArticleExtensionPublic update_article_extension_service(extension_id, article_extension_update)

Update Article Extension

Update an article extension (admin only).

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_extension_public import ArticleExtensionPublic
from tiru_pay_service_api.models.article_extension_update import ArticleExtensionUpdate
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    extension_id = 'extension_id_example' # str | 
    article_extension_update = tiru_pay_service_api.ArticleExtensionUpdate() # ArticleExtensionUpdate | 

    try:
        # Update Article Extension
        api_response = api_instance.update_article_extension_service(extension_id, article_extension_update)
        print("The response of ArticlesApi->update_article_extension_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->update_article_extension_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **extension_id** | **str**|  | 
 **article_extension_update** | [**ArticleExtensionUpdate**](ArticleExtensionUpdate.md)|  | 

### Return type

[**ArticleExtensionPublic**](ArticleExtensionPublic.md)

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

# **update_article_service**
> ArticlePublic update_article_service(article_id, article_update)

Update Article

Update an article.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_public import ArticlePublic
from tiru_pay_service_api.models.article_update import ArticleUpdate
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
    api_instance = tiru_pay_service_api.ArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    article_update = tiru_pay_service_api.ArticleUpdate() # ArticleUpdate | 

    try:
        # Update Article
        api_response = api_instance.update_article_service(article_id, article_update)
        print("The response of ArticlesApi->update_article_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->update_article_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **article_update** | [**ArticleUpdate**](ArticleUpdate.md)|  | 

### Return type

[**ArticlePublic**](ArticlePublic.md)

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

