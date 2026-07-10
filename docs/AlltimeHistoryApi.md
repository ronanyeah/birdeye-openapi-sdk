# \AlltimeHistoryApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_v3_all_time_trades_single**](AlltimeHistoryApi.md#get_defi_v3_all_time_trades_single) | **GET** /defi/v3/all-time/trades/single | All Time Trades (Single)
[**post_defi_v3_all_time_trades_multiple**](AlltimeHistoryApi.md#post_defi_v3_all_time_trades_multiple) | **POST** /defi/v3/all-time/trades/multiple | All Time Trades (Multiple)



## get_defi_v3_all_time_trades_single

> models::InlineObject get_defi_v3_all_time_trades_single(time_frame, address, x_chain, ui_amount_mode)
All Time Trades (Single)

Get all time trades or follow duration transactions for one token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**time_frame** | **String** | Time interval (Example: '24h') | [required] |[default to 24h]
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_defi_v3_all_time_trades_multiple

> models::InlineObject post_defi_v3_all_time_trades_multiple(time_frame, list_address, x_chain, ui_amount_mode)
All Time Trades (Multiple)

Get all time trades or follow duration transactions for multiple tokens. Max to 20 tokens

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**time_frame** | **String** | Time interval (Example: '24h') | [required] |[default to 24h]
**list_address** | **String** | A list of token addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

