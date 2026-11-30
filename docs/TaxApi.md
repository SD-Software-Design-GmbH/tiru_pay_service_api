# tiru_pay_service_api.TaxApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**calculate_next_tax_payment_service**](TaxApi.md#calculate_next_tax_payment_service) | **POST** /tax/calculate-next-tax | Calculate Next Tax Payment
[**create_article_availability_service**](TaxApi.md#create_article_availability_service) | **POST** /tax/availabilities | Create Article Availability
[**export_tax_data_service**](TaxApi.md#export_tax_data_service) | **POST** /tax/export | Export Tax Data
[**get_article_availability_by_country_service**](TaxApi.md#get_article_availability_by_country_service) | **GET** /tax/availabilities/country | Get Article Availability By Country
[**get_article_availability_payment_method_service**](TaxApi.md#get_article_availability_payment_method_service) | **GET** /tax/availability-payment-methods/{entry_id} | Get Article Availability Payment Method
[**get_article_availability_service**](TaxApi.md#get_article_availability_service) | **GET** /tax/availabilities/{availability_id} | Get Article Availability
[**get_country_service**](TaxApi.md#get_country_service) | **GET** /tax/countries/{country_code} | Get Country By Code
[**get_currency_service**](TaxApi.md#get_currency_service) | **GET** /tax/currencies/{currency_code} | Get Currency By Code
[**get_order_position_tax_service**](TaxApi.md#get_order_position_tax_service) | **GET** /tax/positions/{order_position_id}/tax | Get Tax For Order Position
[**get_order_taxes_service**](TaxApi.md#get_order_taxes_service) | **GET** /tax/{order_id}/taxes | Get Taxes For Order
[**get_tax_category_service**](TaxApi.md#get_tax_category_service) | **GET** /tax/categories/{category_id} | Get Tax Category
[**get_tax_payment_history_service**](TaxApi.md#get_tax_payment_history_service) | **GET** /tax/history | Get Tax Payment History
[**list_article_availabilities_service**](TaxApi.md#list_article_availabilities_service) | **GET** /tax/availabilities | List Article Availabilities
[**list_article_availability_payment_methods_service**](TaxApi.md#list_article_availability_payment_methods_service) | **GET** /tax/availability-payment-methods | List Article Availability Payment Methods
[**list_countries_service**](TaxApi.md#list_countries_service) | **GET** /tax/countries | List Countries
[**list_currencies_service**](TaxApi.md#list_currencies_service) | **GET** /tax/currencies | List Currencies
[**list_tax_categories_service**](TaxApi.md#list_tax_categories_service) | **GET** /tax/categories | List Tax Categories
[**update_article_availability_price_service**](TaxApi.md#update_article_availability_price_service) | **PATCH** /tax/availabilities/{availability_id}/price | Update Article Availability Price


# **calculate_next_tax_payment_service**
> TaxPaymentCalculationResponse calculate_next_tax_payment_service(service_ids=service_ids, country_codes=country_codes, tax_category_ids=tax_category_ids, invoice_date_from=invoice_date_from, invoice_date_to=invoice_date_to)

Calculate Next Tax Payment

Calculate the currently open tax payments grouped by country, including offsets from refunds and revocations.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.tax_payment_calculation_response import TaxPaymentCalculationResponse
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    service_ids = ['service_ids_example'] # List[str] | Filter by service IDs. Must be a subset of allowed services. (optional)
    country_codes = ['country_codes_example'] # List[str] | Filter by country codes to calculate taxes for specific countries only. (optional)
    tax_category_ids = ['tax_category_ids_example'] # List[str] | Filter by tax category IDs. (optional)
    invoice_date_from = '2013-10-20' # date | Filter tax entries with invoice_date on or after this date. (optional)
    invoice_date_to = '2013-10-20' # date | Filter tax entries with invoice_date on or before this date. (optional)

    try:
        # Calculate Next Tax Payment
        api_response = api_instance.calculate_next_tax_payment_service(service_ids=service_ids, country_codes=country_codes, tax_category_ids=tax_category_ids, invoice_date_from=invoice_date_from, invoice_date_to=invoice_date_to)
        print("The response of TaxApi->calculate_next_tax_payment_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->calculate_next_tax_payment_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)| Filter by service IDs. Must be a subset of allowed services. | [optional] 
 **country_codes** | [**List[str]**](str.md)| Filter by country codes to calculate taxes for specific countries only. | [optional] 
 **tax_category_ids** | [**List[str]**](str.md)| Filter by tax category IDs. | [optional] 
 **invoice_date_from** | **date**| Filter tax entries with invoice_date on or after this date. | [optional] 
 **invoice_date_to** | **date**| Filter tax entries with invoice_date on or before this date. | [optional] 

### Return type

[**TaxPaymentCalculationResponse**](TaxPaymentCalculationResponse.md)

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

# **create_article_availability_service**
> ArticleAvailabilityPublic create_article_availability_service(article_availability_create)

Create Article Availability

Create a new article availability. Service accounts scoped to their own service; admins to their permitted services.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_availability_create import ArticleAvailabilityCreate
from tiru_pay_service_api.models.article_availability_public import ArticleAvailabilityPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    article_availability_create = tiru_pay_service_api.ArticleAvailabilityCreate() # ArticleAvailabilityCreate | 

    try:
        # Create Article Availability
        api_response = api_instance.create_article_availability_service(article_availability_create)
        print("The response of TaxApi->create_article_availability_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->create_article_availability_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_availability_create** | [**ArticleAvailabilityCreate**](ArticleAvailabilityCreate.md)|  | 

### Return type

[**ArticleAvailabilityPublic**](ArticleAvailabilityPublic.md)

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

# **export_tax_data_service**
> TaxExportJobResponse export_tax_data_service(file_service_id, export_format=export_format, service_ids=service_ids, country_codes=country_codes, tax_category_ids=tax_category_ids, invoice_date_from=invoice_date_from, invoice_date_to=invoice_date_to, sort_by=sort_by, sort_order=sort_order, mark_as_processed=mark_as_processed)

Export Tax Data

Enqueue a tax data export job. Returns a job_id immediately (HTTP 202).
Poll GET /jobs/ with the returned job_id to check status.
Once finished, the result contains the File ID which can be downloaded via GET /files/{file_id}/download.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.tax_export_job_response import TaxExportJobResponse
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    file_service_id = 'file_service_id_example' # str | Service ID the exported file will be stored under.
    export_format = 'csv' # str | Export format: csv, excel, or html. (optional) (default to 'csv')
    service_ids = ['service_ids_example'] # List[str] | Filter export data by service IDs. Must be a subset of allowed services. Defaults to all allowed services. (optional)
    country_codes = ['country_codes_example'] # List[str] | Filter by country codes. (optional)
    tax_category_ids = ['tax_category_ids_example'] # List[str] | Filter by tax category IDs. (optional)
    invoice_date_from = '2013-10-20' # date | Filter tax entries with invoice_date on or after this date. (optional)
    invoice_date_to = '2013-10-20' # date | Filter tax entries with invoice_date on or before this date. (optional)
    sort_by = 'country' # str | Sort the summary section by this field. (optional) (default to 'country')
    sort_order = 'asc' # str | Sort direction for the summary section. (optional) (default to 'asc')
    mark_as_processed = False # bool | Mark exactly the exported tax entries as processed once the file is stored, like POST /tax/process-next-tax. Admin only, needs write access to every exported service. (optional) (default to False)

    try:
        # Export Tax Data
        api_response = api_instance.export_tax_data_service(file_service_id, export_format=export_format, service_ids=service_ids, country_codes=country_codes, tax_category_ids=tax_category_ids, invoice_date_from=invoice_date_from, invoice_date_to=invoice_date_to, sort_by=sort_by, sort_order=sort_order, mark_as_processed=mark_as_processed)
        print("The response of TaxApi->export_tax_data_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->export_tax_data_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file_service_id** | **str**| Service ID the exported file will be stored under. | 
 **export_format** | **str**| Export format: csv, excel, or html. | [optional] [default to &#39;csv&#39;]
 **service_ids** | [**List[str]**](str.md)| Filter export data by service IDs. Must be a subset of allowed services. Defaults to all allowed services. | [optional] 
 **country_codes** | [**List[str]**](str.md)| Filter by country codes. | [optional] 
 **tax_category_ids** | [**List[str]**](str.md)| Filter by tax category IDs. | [optional] 
 **invoice_date_from** | **date**| Filter tax entries with invoice_date on or after this date. | [optional] 
 **invoice_date_to** | **date**| Filter tax entries with invoice_date on or before this date. | [optional] 
 **sort_by** | **str**| Sort the summary section by this field. | [optional] [default to &#39;country&#39;]
 **sort_order** | **str**| Sort direction for the summary section. | [optional] [default to &#39;asc&#39;]
 **mark_as_processed** | **bool**| Mark exactly the exported tax entries as processed once the file is stored, like POST /tax/process-next-tax. Admin only, needs write access to every exported service. | [optional] [default to False]

### Return type

[**TaxExportJobResponse**](TaxExportJobResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_article_availability_by_country_service**
> ArticleAvailabilityPublic get_article_availability_by_country_service(article_id=article_id, article_extension_id=article_extension_id, country_code=country_code)

Get Article Availability By Country

Get the article availability for a specific country by country_code.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_availability_public import ArticleAvailabilityPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    article_id = 'article_id_example' # str |  (optional)
    article_extension_id = 'article_extension_id_example' # str |  (optional)
    country_code = 'country_code_example' # str |  (optional)

    try:
        # Get Article Availability By Country
        api_response = api_instance.get_article_availability_by_country_service(article_id=article_id, article_extension_id=article_extension_id, country_code=country_code)
        print("The response of TaxApi->get_article_availability_by_country_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_article_availability_by_country_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | [optional] 
 **article_extension_id** | **str**|  | [optional] 
 **country_code** | **str**|  | [optional] 

### Return type

[**ArticleAvailabilityPublic**](ArticleAvailabilityPublic.md)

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

# **get_article_availability_payment_method_service**
> ArticleAvailabilityPaymentMethodPublic get_article_availability_payment_method_service(entry_id)

Get Article Availability Payment Method

Get a single ArticleAvailabilityPaymentMethod by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_availability_payment_method_public import ArticleAvailabilityPaymentMethodPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    entry_id = 'entry_id_example' # str | 

    try:
        # Get Article Availability Payment Method
        api_response = api_instance.get_article_availability_payment_method_service(entry_id)
        print("The response of TaxApi->get_article_availability_payment_method_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_article_availability_payment_method_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entry_id** | **str**|  | 

### Return type

[**ArticleAvailabilityPaymentMethodPublic**](ArticleAvailabilityPaymentMethodPublic.md)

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

# **get_article_availability_service**
> ArticleAvailabilityPublic get_article_availability_service(availability_id, article_id=article_id, article_extension_id=article_extension_id, tax_category_id=tax_category_id)

Get Article Availability

Get a single article availability.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_availability_public import ArticleAvailabilityPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    availability_id = 'availability_id_example' # str | 
    article_id = 'article_id_example' # str |  (optional)
    article_extension_id = 'article_extension_id_example' # str |  (optional)
    tax_category_id = 'tax_category_id_example' # str |  (optional)

    try:
        # Get Article Availability
        api_response = api_instance.get_article_availability_service(availability_id, article_id=article_id, article_extension_id=article_extension_id, tax_category_id=tax_category_id)
        print("The response of TaxApi->get_article_availability_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_article_availability_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **availability_id** | **str**|  | 
 **article_id** | **str**|  | [optional] 
 **article_extension_id** | **str**|  | [optional] 
 **tax_category_id** | **str**|  | [optional] 

### Return type

[**ArticleAvailabilityPublic**](ArticleAvailabilityPublic.md)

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

# **get_country_service**
> CountryPublicExtended get_country_service(country_code)

Get Country By Code

Get a single country by code.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.country_public_extended import CountryPublicExtended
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    country_code = 'country_code_example' # str | 

    try:
        # Get Country By Code
        api_response = api_instance.get_country_service(country_code)
        print("The response of TaxApi->get_country_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_country_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **country_code** | **str**|  | 

### Return type

[**CountryPublicExtended**](CountryPublicExtended.md)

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

# **get_currency_service**
> CurrencyPublic get_currency_service(currency_code)

Get Currency By Code

Get a single currency by code.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.currency_public import CurrencyPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    currency_code = 'currency_code_example' # str | 

    try:
        # Get Currency By Code
        api_response = api_instance.get_currency_service(currency_code)
        print("The response of TaxApi->get_currency_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_currency_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **currency_code** | **str**|  | 

### Return type

[**CurrencyPublic**](CurrencyPublic.md)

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

# **get_order_position_tax_service**
> OrderPositionTax get_order_position_tax_service(order_position_id)

Get Tax For Order Position

Get the tax entry for a specific order position.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_position_tax import OrderPositionTax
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    order_position_id = 'order_position_id_example' # str | ID of the order position

    try:
        # Get Tax For Order Position
        api_response = api_instance.get_order_position_tax_service(order_position_id)
        print("The response of TaxApi->get_order_position_tax_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_order_position_tax_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_position_id** | **str**| ID of the order position | 

### Return type

[**OrderPositionTax**](OrderPositionTax.md)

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

# **get_order_taxes_service**
> List[OrderPositionTax] get_order_taxes_service(order_id, tax_status=tax_status)

Get Taxes For Order

Get all tax entries for all positions in a given order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_position_tax import OrderPositionTax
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    order_id = 'order_id_example' # str | ID of the order
    tax_status = tiru_pay_service_api.TaxStatus() # TaxStatus | Filter by tax status. (optional)

    try:
        # Get Taxes For Order
        api_response = api_instance.get_order_taxes_service(order_id, tax_status=tax_status)
        print("The response of TaxApi->get_order_taxes_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_order_taxes_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| ID of the order | 
 **tax_status** | [**TaxStatus**](.md)| Filter by tax status. | [optional] 

### Return type

[**List[OrderPositionTax]**](OrderPositionTax.md)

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

# **get_tax_category_service**
> TaxCategoryPublicExtended get_tax_category_service(category_id)

Get Tax Category

Get a single tax category by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.tax_category_public_extended import TaxCategoryPublicExtended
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    category_id = 'category_id_example' # str | 

    try:
        # Get Tax Category
        api_response = api_instance.get_tax_category_service(category_id)
        print("The response of TaxApi->get_tax_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_tax_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 

### Return type

[**TaxCategoryPublicExtended**](TaxCategoryPublicExtended.md)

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

# **get_tax_payment_history_service**
> TaxHistoryResponse get_tax_payment_history_service(service_ids=service_ids, country_codes=country_codes, tax_category_ids=tax_category_ids, invoice_date_from=invoice_date_from, invoice_date_to=invoice_date_to)

Get Tax Payment History

Return all processed tax entries (PAID, REFUND_OFFSET, REVOKED_OFFSET, REVOKED_AFTER_PAYMENT_OFFSET), grouped by country.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.tax_history_response import TaxHistoryResponse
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    service_ids = ['service_ids_example'] # List[str] | Filter by service IDs. Must be a subset of allowed services. (optional)
    country_codes = ['country_codes_example'] # List[str] | Filter by country codes. (optional)
    tax_category_ids = ['tax_category_ids_example'] # List[str] | Filter by tax category IDs. (optional)
    invoice_date_from = '2013-10-20' # date | Filter entries with invoice_date on or after this date. (optional)
    invoice_date_to = '2013-10-20' # date | Filter entries with invoice_date on or before this date. (optional)

    try:
        # Get Tax Payment History
        api_response = api_instance.get_tax_payment_history_service(service_ids=service_ids, country_codes=country_codes, tax_category_ids=tax_category_ids, invoice_date_from=invoice_date_from, invoice_date_to=invoice_date_to)
        print("The response of TaxApi->get_tax_payment_history_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->get_tax_payment_history_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)| Filter by service IDs. Must be a subset of allowed services. | [optional] 
 **country_codes** | [**List[str]**](str.md)| Filter by country codes. | [optional] 
 **tax_category_ids** | [**List[str]**](str.md)| Filter by tax category IDs. | [optional] 
 **invoice_date_from** | **date**| Filter entries with invoice_date on or after this date. | [optional] 
 **invoice_date_to** | **date**| Filter entries with invoice_date on or before this date. | [optional] 

### Return type

[**TaxHistoryResponse**](TaxHistoryResponse.md)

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

# **list_article_availabilities_service**
> PaginatedResultArticleAvailabilityPublic list_article_availabilities_service(article_id=article_id, article_extension_id=article_extension_id, tax_category_id=tax_category_id, offset=offset, limit=limit)

List Article Availabilities

List article availabilities with optional filters.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_availability_public import PaginatedResultArticleAvailabilityPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    article_id = 'article_id_example' # str |  (optional)
    article_extension_id = 'article_extension_id_example' # str |  (optional)
    tax_category_id = 'tax_category_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # List Article Availabilities
        api_response = api_instance.list_article_availabilities_service(article_id=article_id, article_extension_id=article_extension_id, tax_category_id=tax_category_id, offset=offset, limit=limit)
        print("The response of TaxApi->list_article_availabilities_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->list_article_availabilities_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | [optional] 
 **article_extension_id** | **str**|  | [optional] 
 **tax_category_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultArticleAvailabilityPublic**](PaginatedResultArticleAvailabilityPublic.md)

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

# **list_article_availability_payment_methods_service**
> List[ArticleAvailabilityPaymentMethodPublic] list_article_availability_payment_methods_service(article_availability_id, is_enabled=is_enabled)

List Article Availability Payment Methods

List payment methods for an article availability.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_availability_payment_method_public import ArticleAvailabilityPaymentMethodPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    article_availability_id = 'article_availability_id_example' # str | 
    is_enabled = True # bool |  (optional)

    try:
        # List Article Availability Payment Methods
        api_response = api_instance.list_article_availability_payment_methods_service(article_availability_id, is_enabled=is_enabled)
        print("The response of TaxApi->list_article_availability_payment_methods_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->list_article_availability_payment_methods_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_availability_id** | **str**|  | 
 **is_enabled** | **bool**|  | [optional] 

### Return type

[**List[ArticleAvailabilityPaymentMethodPublic]**](ArticleAvailabilityPaymentMethodPublic.md)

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

# **list_countries_service**
> PaginatedResultCountryPublicExtended list_countries_service(offset=offset, limit=limit)

List Countries

List all countries.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_country_public_extended import PaginatedResultCountryPublicExtended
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # List Countries
        api_response = api_instance.list_countries_service(offset=offset, limit=limit)
        print("The response of TaxApi->list_countries_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->list_countries_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCountryPublicExtended**](PaginatedResultCountryPublicExtended.md)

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

# **list_currencies_service**
> PaginatedResultCurrencyPublic list_currencies_service(offset=offset, limit=limit)

List Currencies

List all currencies.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_currency_public import PaginatedResultCurrencyPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # List Currencies
        api_response = api_instance.list_currencies_service(offset=offset, limit=limit)
        print("The response of TaxApi->list_currencies_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->list_currencies_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultCurrencyPublic**](PaginatedResultCurrencyPublic.md)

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

# **list_tax_categories_service**
> PaginatedResultTaxCategoryPublicExtended list_tax_categories_service(country_codes=country_codes, offset=offset, limit=limit)

List Tax Categories

List all tax categories, optionally filtered by country codes.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_tax_category_public_extended import PaginatedResultTaxCategoryPublicExtended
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    country_codes = ['country_codes_example'] # List[Optional[str]] | Filter by country codes (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # List Tax Categories
        api_response = api_instance.list_tax_categories_service(country_codes=country_codes, offset=offset, limit=limit)
        print("The response of TaxApi->list_tax_categories_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->list_tax_categories_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **country_codes** | [**List[Optional[str]]**](str.md)| Filter by country codes | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultTaxCategoryPublicExtended**](PaginatedResultTaxCategoryPublicExtended.md)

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

# **update_article_availability_price_service**
> ArticleAvailabilityPublic update_article_availability_price_service(availability_id, article_availability_price_update)

Update Article Availability Price

Replace the availability's own price. Takes effect immediately for new orders.

Existing subscriptions keep their price; use a scheduled price change to move them
to a new one. Send no price to inherit the article's or extension's price again.
Rejected while a price change for this availability is being prepared or published, or one
for the article's or extension's price while the availability inherits it or would inherit it again.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_availability_price_update import ArticleAvailabilityPriceUpdate
from tiru_pay_service_api.models.article_availability_public import ArticleAvailabilityPublic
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
    api_instance = tiru_pay_service_api.TaxApi(api_client)
    availability_id = 'availability_id_example' # str | 
    article_availability_price_update = tiru_pay_service_api.ArticleAvailabilityPriceUpdate() # ArticleAvailabilityPriceUpdate | 

    try:
        # Update Article Availability Price
        api_response = api_instance.update_article_availability_price_service(availability_id, article_availability_price_update)
        print("The response of TaxApi->update_article_availability_price_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxApi->update_article_availability_price_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **availability_id** | **str**|  | 
 **article_availability_price_update** | [**ArticleAvailabilityPriceUpdate**](ArticleAvailabilityPriceUpdate.md)|  | 

### Return type

[**ArticleAvailabilityPublic**](ArticleAvailabilityPublic.md)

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

