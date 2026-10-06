# tiru_pay_service_api.ExchangeRatesApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**calculate_all_exchange_rates_service**](ExchangeRatesApi.md#calculate_all_exchange_rates_service) | **POST** /rates/calculate_all | Calculate All Exchange Rates
[**calculate_exchange_rates_service**](ExchangeRatesApi.md#calculate_exchange_rates_service) | **POST** /rates/calculate | Calculate Exchange Rates
[**list_exchange_rates_service**](ExchangeRatesApi.md#list_exchange_rates_service) | **GET** /rates/ | List Exchange Rates


# **calculate_all_exchange_rates_service**
> ExchangeRateAllCalculationResult calculate_all_exchange_rates_service(value=value, value_currency=value_currency)

Calculate All Exchange Rates

Calculate all exchange rates. Warning: Exchange rate calculations are estimations and DIFFER from the actual amount your payment provider will exchange you.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.exchange_rate_all_calculation_result import ExchangeRateAllCalculationResult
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
    api_instance = tiru_pay_service_api.ExchangeRatesApi(api_client)
    value = tiru_pay_service_api.Value() # Value | The input value in the value_currency. (optional)
    value_currency = 'EUR' # str | The currency of the input value. (optional) (default to 'EUR')

    try:
        # Calculate All Exchange Rates
        api_response = api_instance.calculate_all_exchange_rates_service(value=value, value_currency=value_currency)
        print("The response of ExchangeRatesApi->calculate_all_exchange_rates_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ExchangeRatesApi->calculate_all_exchange_rates_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **value** | [**Value**](.md)| The input value in the value_currency. | [optional] 
 **value_currency** | **str**| The currency of the input value. | [optional] [default to &#39;EUR&#39;]

### Return type

[**ExchangeRateAllCalculationResult**](ExchangeRateAllCalculationResult.md)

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

# **calculate_exchange_rates_service**
> ExchangeRateCalculationResult calculate_exchange_rates_service(value=value, value_currency=value_currency, result_currency=result_currency)

Calculate Exchange Rates

Calculate exchange rates, using an input value with currency and calculates the converted result. Warning: Exchange rate calculations are estimations and DIFFER from the actual amount your payment provider will exchange you.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.exchange_rate_calculation_result import ExchangeRateCalculationResult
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
    api_instance = tiru_pay_service_api.ExchangeRatesApi(api_client)
    value = tiru_pay_service_api.Value() # Value | The input value in the value_currency. (optional)
    value_currency = 'EUR' # str | The currency of the input value. (optional) (default to 'EUR')
    result_currency = 'USD' # str | The requested currency of the result value. (optional) (default to 'USD')

    try:
        # Calculate Exchange Rates
        api_response = api_instance.calculate_exchange_rates_service(value=value, value_currency=value_currency, result_currency=result_currency)
        print("The response of ExchangeRatesApi->calculate_exchange_rates_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ExchangeRatesApi->calculate_exchange_rates_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **value** | [**Value**](.md)| The input value in the value_currency. | [optional] 
 **value_currency** | **str**| The currency of the input value. | [optional] [default to &#39;EUR&#39;]
 **result_currency** | **str**| The requested currency of the result value. | [optional] [default to &#39;USD&#39;]

### Return type

[**ExchangeRateCalculationResult**](ExchangeRateCalculationResult.md)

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

# **list_exchange_rates_service**
> ExchangeRates list_exchange_rates_service()

List Exchange Rates

List exchange rates, currently used by TiruPay to inform admins on expected exchange rates

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.exchange_rates import ExchangeRates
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
    api_instance = tiru_pay_service_api.ExchangeRatesApi(api_client)

    try:
        # List Exchange Rates
        api_response = api_instance.list_exchange_rates_service()
        print("The response of ExchangeRatesApi->list_exchange_rates_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ExchangeRatesApi->list_exchange_rates_service: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ExchangeRates**](ExchangeRates.md)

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

