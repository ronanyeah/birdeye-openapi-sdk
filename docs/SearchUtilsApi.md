# \SearchUtilsApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_v3_search**](SearchUtilsApi.md#get_defi_v3_search) | **GET** /defi/v3/search | Search - Token, market Data
[**get_utils_v1_credits**](SearchUtilsApi.md#get_utils_v1_credits) | **GET** /utils/v1/credits | Utils - Credits Usage of current account



## get_defi_v3_search

> models::SearchResponse get_defi_v3_search(sort_by, sort_type, chain, keyword, target, search_mode, search_by, verify_token, markets, offset, limit, ui_amount_mode)
Search - Token, market Data

Search for tokens and market data by providing a name, symbol, token address, or market address.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sort_by** | **String** | Specify the sort field. | [required] |[default to volume_24h_usd]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**chain** | Option<**String**> | Specify the chain. |  |[default to all]
**keyword** | Option<**String**> |  |  |
**target** | Option<**String**> | An option to search tokens based on their expected results as token, market, or both. |  |[default to all]
**search_mode** | Option<**String**> | An option to search tokens with exact match or partially match. |  |[default to exact]
**search_by** | Option<**String**> | An option to search tokens by symbol, name, or both. |  |[default to symbol]
**verify_token** | Option<**bool**> | A filter to retrieve tokens based on their verification status (supported on Solana). |  |
**markets** | Option<**String**> | A comma-separated list of market sources to filter results (supported on Solana). Available options: ['Raydium', 'Raydium CP', 'Raydium Clamm', 'Meteora', 'Meteora DLMM', 'Fluxbeam', 'Pump.fun', 'OpenBook', 'OpenBook V2', 'Orca']. |  |
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 20]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::SearchResponse**](SearchResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_utils_v1_credits

> models::UtilsCreditsUsageResponse get_utils_v1_credits(time_from, time_to)
Utils - Credits Usage of current account

Retrieve credit usage of current account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**time_from** | Option<**i32**> | Specify the start time using unix timestamps in seconds |  |
**time_to** | Option<**i32**> | Specify the end time using unix timestamps in seconds |  |

### Return type

[**models::UtilsCreditsUsageResponse**](UtilsCreditsUsageResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

