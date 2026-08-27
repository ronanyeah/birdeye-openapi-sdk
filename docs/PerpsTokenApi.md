# \PerpsTokenApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_perps_v1_token_liquidation_map**](PerpsTokenApi.md#get_perps_v1_token_liquidation_map) | **GET** /perps/v1/token/liquidation_map | Perps - Token Liquidation Map
[**get_perps_v1_token_list**](PerpsTokenApi.md#get_perps_v1_token_list) | **GET** /perps/v1/token/list | Perps - Token List
[**get_perps_v1_token_open_positions**](PerpsTokenApi.md#get_perps_v1_token_open_positions) | **GET** /perps/v1/token/open_positions | Perps - Token Open Positions
[**get_perps_v1_token_overview**](PerpsTokenApi.md#get_perps_v1_token_overview) | **GET** /perps/v1/token/overview | Perps - Token Overview



## get_perps_v1_token_liquidation_map

> models::PerpTokenLiquidationMapResponse get_perps_v1_token_liquidation_map(token, x_perp)
Perps - Token Liquidation Map



### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | The symbol of a coin/token (e.g: BTC, SOL, ETH). | [required] |
**x_perp** | Option<**String**> | Specify the perpetuals exchange. Currently supports hyperliquid. |  |[default to hyperliquid]

### Return type

[**models::PerpTokenLiquidationMapResponse**](PerpTokenLiquidationMapResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_perps_v1_token_list

> models::PerpTokenListResponse get_perps_v1_token_list(x_perp, time_frame, sort_by, sort_type, offset, limit)
Perps - Token List



### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_perp** | Option<**String**> | Specify the perpetuals exchange. Currently supports hyperliquid. |  |[default to hyperliquid]
**time_frame** | Option<**String**> |  |  |[default to all]
**sort_by** | Option<**String**> |  |  |[default to open_interest]
**sort_type** | Option<**String**> | Specify the sort order. |  |[default to desc]
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 10]

### Return type

[**models::PerpTokenListResponse**](PerpTokenListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_perps_v1_token_open_positions

> models::PerpTokenOpenPositionsResponse get_perps_v1_token_open_positions(token, x_perp, sort_by, sort_type, offset, limit)
Perps - Token Open Positions



### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | The symbol of a coin/token (e.g: BTC, SOL, ETH). | [required] |
**x_perp** | Option<**String**> | Specify the perpetuals exchange. Currently supports hyperliquid. |  |[default to hyperliquid]
**sort_by** | Option<**String**> |  |  |[default to open_time]
**sort_type** | Option<**String**> | Specify the sort order. |  |[default to desc]
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 10]

### Return type

[**models::PerpTokenOpenPositionsResponse**](PerpTokenOpenPositionsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_perps_v1_token_overview

> models::PerpTokenOverviewResponse get_perps_v1_token_overview(token, x_perp)
Perps - Token Overview



### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | The symbol of a coin/token (e.g: BTC, SOL, ETH). | [required] |
**x_perp** | Option<**String**> | Specify the perpetuals exchange. Currently supports hyperliquid. |  |[default to hyperliquid]

### Return type

[**models::PerpTokenOverviewResponse**](PerpTokenOverviewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

