# tiru_pay_service_api.IdentityApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**exchange_jwt_auth_code_service**](IdentityApi.md#exchange_jwt_auth_code_service) | **POST** /identity/token/code | Exchange Tirupay Jwtprovisioningauthcoderesponse For Jwt Token
[**exchange_jwt_token_service**](IdentityApi.md#exchange_jwt_token_service) | **POST** /identity/token/exchange | Exchange External Service Jwt Token
[**validate_access_token_service**](IdentityApi.md#validate_access_token_service) | **GET** /identity/validate | Validate Access Token


# **exchange_jwt_auth_code_service**
> AuthTokenResponse exchange_jwt_auth_code_service(code)

Exchange Tirupay Jwtprovisioningauthcoderesponse For Jwt Token

Exchange TiruPay JWTProvisioningAuthCodeResponse for a JWT token

### Example


```python
import tiru_pay_service_api
from tiru_pay_service_api.models.auth_token_response import AuthTokenResponse
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)


# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.IdentityApi(api_client)
    code = 'code_example' # str | 

    try:
        # Exchange Tirupay Jwtprovisioningauthcoderesponse For Jwt Token
        api_response = api_instance.exchange_jwt_auth_code_service(code)
        print("The response of IdentityApi->exchange_jwt_auth_code_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IdentityApi->exchange_jwt_auth_code_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**|  | 

### Return type

[**AuthTokenResponse**](AuthTokenResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **exchange_jwt_token_service**
> JWTProvisioningAuthCodeResponse exchange_jwt_token_service(exchange_token_request)

Exchange External Service Jwt Token

Exchange an external JWT for a TiruPay JWTProvisioningAuthCodeResponse

### Example


```python
import tiru_pay_service_api
from tiru_pay_service_api.models.exchange_token_request import ExchangeTokenRequest
from tiru_pay_service_api.models.jwt_provisioning_auth_code_response import JWTProvisioningAuthCodeResponse
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)


# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.IdentityApi(api_client)
    exchange_token_request = tiru_pay_service_api.ExchangeTokenRequest() # ExchangeTokenRequest | 

    try:
        # Exchange External Service Jwt Token
        api_response = api_instance.exchange_jwt_token_service(exchange_token_request)
        print("The response of IdentityApi->exchange_jwt_token_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IdentityApi->exchange_jwt_token_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **exchange_token_request** | [**ExchangeTokenRequest**](ExchangeTokenRequest.md)|  | 

### Return type

[**JWTProvisioningAuthCodeResponse**](JWTProvisioningAuthCodeResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_access_token_service**
> UserDetailedPublic validate_access_token_service()

Validate Access Token

Validate the TiruPay access token and return the user identity id.
:param current_user: The current user making the request
:return: User id

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.user_detailed_public import UserDetailedPublic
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
    api_instance = tiru_pay_service_api.IdentityApi(api_client)

    try:
        # Validate Access Token
        api_response = api_instance.validate_access_token_service()
        print("The response of IdentityApi->validate_access_token_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IdentityApi->validate_access_token_service: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**UserDetailedPublic**](UserDetailedPublic.md)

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

