# \SecurityApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_token_security**](SecurityApi.md#get_defi_token_security) | **GET** /defi/token_security | Token - Security



## get_defi_token_security

> models::DefiTokenSecurityResponse get_defi_token_security(address, x_chain)
Token - Security

Retrieve security information of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks except Sui. |  |[default to solana]

### Return type

[**models::DefiTokenSecurityResponse**](DefiTokenSecurityResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

