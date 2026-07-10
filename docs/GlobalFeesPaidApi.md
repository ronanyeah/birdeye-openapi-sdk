# \GlobalFeesPaidApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_v3_token_fee_multiple**](GlobalFeesPaidApi.md#get_defi_v3_token_fee_multiple) | **GET** /defi/v3/token/fee/multiple | Token - Fee (Multiple)
[**get_defi_v3_token_fee_single**](GlobalFeesPaidApi.md#get_defi_v3_token_fee_single) | **GET** /defi/v3/token/fee/single | Token - Fee (Single)



## get_defi_v3_token_fee_multiple

> models::DefiTokenFeeMultipleResponse get_defi_v3_token_fee_multiple(list_address, x_chain, interval)
Token - Fee (Multiple)

Get global fees paid data for multiple tokens.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address** | **String** | A list of token addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**interval** | Option<**String**> | A list of intervals separated by comma (,). Supported values: alltime, 24h, 8h, 4h, 2h, 1h, 30m, 15m, 5m, 1m. Maximum 3 timeframes per request. |  |

### Return type

[**models::DefiTokenFeeMultipleResponse**](DefiTokenFeeMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_fee_single

> models::DefiTokenFeeSingleResponse get_defi_v3_token_fee_single(address, x_chain, interval)
Token - Fee (Single)

Get global fees paid data for a single token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**interval** | Option<**String**> | A list of intervals separated by comma (,). Supported values: alltime, 24h, 8h, 4h, 2h, 1h, 30m, 15m, 5m, 1m. Maximum 3 timeframes per request. |  |

### Return type

[**models::DefiTokenFeeSingleResponse**](DefiTokenFeeSingleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

