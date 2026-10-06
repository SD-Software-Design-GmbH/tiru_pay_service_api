# tiru_pay_service_api.ServicesApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_service_feature_service**](ServicesApi.md#add_service_feature_service) | **POST** /services/me/features | Add Own Service Feature
[**create_order_sequence_service**](ServicesApi.md#create_order_sequence_service) | **POST** /services/me/sequences | Create Order Sequence
[**delete_my_service_feature_service**](ServicesApi.md#delete_my_service_feature_service) | **DELETE** /services/me/features/{feature_id} | Delete My Service Feature
[**get_invoice_sequence_service**](ServicesApi.md#get_invoice_sequence_service) | **GET** /services/me/invoice-sequences/{document_type} | Get Own Invoice Sequence
[**get_order_sequence_service**](ServicesApi.md#get_order_sequence_service) | **GET** /services/me/sequences/ | Get Own Sequence
[**get_own_service_feature_service**](ServicesApi.md#get_own_service_feature_service) | **GET** /services/me/features/{feature_id} | Get Own Service Feature
[**get_own_service_permissions_service**](ServicesApi.md#get_own_service_permissions_service) | **GET** /services/me/features | Get Own Service Features
[**get_own_service_service**](ServicesApi.md#get_own_service_service) | **GET** /services/me | Get Own Service
[**update_invoice_sequence_service**](ServicesApi.md#update_invoice_sequence_service) | **PUT** /services/me/invoice-sequences/{document_type} | Update Own Invoice Sequence
[**update_order_sequence_service**](ServicesApi.md#update_order_sequence_service) | **PUT** /services/me/sequences | Update Order Sequence
[**update_own_service**](ServicesApi.md#update_own_service) | **PUT** /services/me | Update Own Service
[**update_own_service_feature_service**](ServicesApi.md#update_own_service_feature_service) | **PUT** /services/me/features/{feature_id} | Update Own Service Feature


# **add_service_feature_service**
> FeaturePublic add_service_feature_service(feature_create)

Add Own Service Feature

Add a new feature to the only service linked to this service account.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.feature_create import FeatureCreate
from tiru_pay_service_api.models.feature_public import FeaturePublic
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    feature_create = tiru_pay_service_api.FeatureCreate() # FeatureCreate | 

    try:
        # Add Own Service Feature
        api_response = api_instance.add_service_feature_service(feature_create)
        print("The response of ServicesApi->add_service_feature_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->add_service_feature_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feature_create** | [**FeatureCreate**](FeatureCreate.md)|  | 

### Return type

[**FeaturePublic**](FeaturePublic.md)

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

# **create_order_sequence_service**
> OrderSequencePublic create_order_sequence_service(order_sequence_create)

Create Order Sequence

Create an order sequence.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_sequence_create import OrderSequenceCreate
from tiru_pay_service_api.models.order_sequence_public import OrderSequencePublic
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    order_sequence_create = tiru_pay_service_api.OrderSequenceCreate() # OrderSequenceCreate | 

    try:
        # Create Order Sequence
        api_response = api_instance.create_order_sequence_service(order_sequence_create)
        print("The response of ServicesApi->create_order_sequence_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->create_order_sequence_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_sequence_create** | [**OrderSequenceCreate**](OrderSequenceCreate.md)|  | 

### Return type

[**OrderSequencePublic**](OrderSequencePublic.md)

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

# **delete_my_service_feature_service**
> delete_my_service_feature_service(feature_id)

Delete My Service Feature

Delete a feature of the single service linked to this service account.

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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    feature_id = 'feature_id_example' # str | 

    try:
        # Delete My Service Feature
        api_instance.delete_my_service_feature_service(feature_id)
    except Exception as e:
        print("Exception when calling ServicesApi->delete_my_service_feature_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feature_id** | **str**|  | 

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

# **get_invoice_sequence_service**
> InvoiceSequencePublic get_invoice_sequence_service(document_type)

Get Own Invoice Sequence

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.invoice_document_type import InvoiceDocumentType
from tiru_pay_service_api.models.invoice_sequence_public import InvoiceSequencePublic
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    document_type = tiru_pay_service_api.InvoiceDocumentType() # InvoiceDocumentType | 

    try:
        # Get Own Invoice Sequence
        api_response = api_instance.get_invoice_sequence_service(document_type)
        print("The response of ServicesApi->get_invoice_sequence_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->get_invoice_sequence_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_type** | [**InvoiceDocumentType**](.md)|  | 

### Return type

[**InvoiceSequencePublic**](InvoiceSequencePublic.md)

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

# **get_order_sequence_service**
> OrderSequencePublic get_order_sequence_service()

Get Own Sequence

Get the current order sequence which is used to generate sequential order numbers.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_sequence_public import OrderSequencePublic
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)

    try:
        # Get Own Sequence
        api_response = api_instance.get_order_sequence_service()
        print("The response of ServicesApi->get_order_sequence_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->get_order_sequence_service: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**OrderSequencePublic**](OrderSequencePublic.md)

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

# **get_own_service_feature_service**
> FeaturePublic get_own_service_feature_service(feature_id)

Get Own Service Feature

Retrieve a specific feature for the single linked service.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.feature_public import FeaturePublic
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    feature_id = 'feature_id_example' # str | 

    try:
        # Get Own Service Feature
        api_response = api_instance.get_own_service_feature_service(feature_id)
        print("The response of ServicesApi->get_own_service_feature_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->get_own_service_feature_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feature_id** | **str**|  | 

### Return type

[**FeaturePublic**](FeaturePublic.md)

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

# **get_own_service_permissions_service**
> List[FeaturePublic] get_own_service_permissions_service()

Get Own Service Features

Returns the features of the single service this service account is linked to.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.feature_public import FeaturePublic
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)

    try:
        # Get Own Service Features
        api_response = api_instance.get_own_service_permissions_service()
        print("The response of ServicesApi->get_own_service_permissions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->get_own_service_permissions_service: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[FeaturePublic]**](FeaturePublic.md)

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

# **get_own_service_service**
> ServicePublic get_own_service_service()

Get Own Service

Returns the single service this service-account is linked to.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_public import ServicePublic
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)

    try:
        # Get Own Service
        api_response = api_instance.get_own_service_service()
        print("The response of ServicesApi->get_own_service_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->get_own_service_service: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ServicePublic**](ServicePublic.md)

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

# **update_invoice_sequence_service**
> InvoiceSequencePublic update_invoice_sequence_service(document_type, invoice_sequence_update)

Update Own Invoice Sequence

Update the invoice sequence for a document type. Use with caution — setting next_sequence below the current value can produce duplicate invoice numbers.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.invoice_document_type import InvoiceDocumentType
from tiru_pay_service_api.models.invoice_sequence_public import InvoiceSequencePublic
from tiru_pay_service_api.models.invoice_sequence_update import InvoiceSequenceUpdate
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    document_type = tiru_pay_service_api.InvoiceDocumentType() # InvoiceDocumentType | 
    invoice_sequence_update = tiru_pay_service_api.InvoiceSequenceUpdate() # InvoiceSequenceUpdate | 

    try:
        # Update Own Invoice Sequence
        api_response = api_instance.update_invoice_sequence_service(document_type, invoice_sequence_update)
        print("The response of ServicesApi->update_invoice_sequence_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->update_invoice_sequence_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_type** | [**InvoiceDocumentType**](.md)|  | 
 **invoice_sequence_update** | [**InvoiceSequenceUpdate**](InvoiceSequenceUpdate.md)|  | 

### Return type

[**InvoiceSequencePublic**](InvoiceSequencePublic.md)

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

# **update_order_sequence_service**
> OrderSequencePublic update_order_sequence_service(order_sequence_update)

Update Order Sequence

Update the order sequence. This should be used with caution, as it can lead to duplicate order numbers if not used correctly.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_sequence_public import OrderSequencePublic
from tiru_pay_service_api.models.order_sequence_update import OrderSequenceUpdate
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    order_sequence_update = tiru_pay_service_api.OrderSequenceUpdate() # OrderSequenceUpdate | 

    try:
        # Update Order Sequence
        api_response = api_instance.update_order_sequence_service(order_sequence_update)
        print("The response of ServicesApi->update_order_sequence_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->update_order_sequence_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_sequence_update** | [**OrderSequenceUpdate**](OrderSequenceUpdate.md)|  | 

### Return type

[**OrderSequencePublic**](OrderSequencePublic.md)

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

# **update_own_service**
> ServicePublic update_own_service(service_update)

Update Own Service

Update the single service linked to this service account.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_public import ServicePublic
from tiru_pay_service_api.models.service_update import ServiceUpdate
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    service_update = tiru_pay_service_api.ServiceUpdate() # ServiceUpdate | 

    try:
        # Update Own Service
        api_response = api_instance.update_own_service(service_update)
        print("The response of ServicesApi->update_own_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->update_own_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_update** | [**ServiceUpdate**](ServiceUpdate.md)|  | 

### Return type

[**ServicePublic**](ServicePublic.md)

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

# **update_own_service_feature_service**
> FeaturePublic update_own_service_feature_service(feature_id, feature_update)

Update Own Service Feature

Update a feature of the single service linked to this service account.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.feature_public import FeaturePublic
from tiru_pay_service_api.models.feature_update import FeatureUpdate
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
    api_instance = tiru_pay_service_api.ServicesApi(api_client)
    feature_id = 'feature_id_example' # str | 
    feature_update = tiru_pay_service_api.FeatureUpdate() # FeatureUpdate | 

    try:
        # Update Own Service Feature
        api_response = api_instance.update_own_service_feature_service(feature_id, feature_update)
        print("The response of ServicesApi->update_own_service_feature_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServicesApi->update_own_service_feature_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feature_id** | **str**|  | 
 **feature_update** | [**FeatureUpdate**](FeatureUpdate.md)|  | 

### Return type

[**FeaturePublic**](FeaturePublic.md)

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

