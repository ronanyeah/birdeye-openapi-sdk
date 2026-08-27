# \PerpsWalletApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_perps_v1_wallet_list**](PerpsWalletApi.md#get_perps_v1_wallet_list) | **GET** /perps/v1/wallet/list | Perps - Wallet List
[**get_perps_v1_wallet_open_positions**](PerpsWalletApi.md#get_perps_v1_wallet_open_positions) | **GET** /perps/v1/wallet/open_positions | Perps - Wallet Open Positions
[**get_perps_v1_wallet_overview**](PerpsWalletApi.md#get_perps_v1_wallet_overview) | **GET** /perps/v1/wallet/overview | Perps - Wallet Overview



## get_perps_v1_wallet_list

> models::PerpWalletListResponse get_perps_v1_wallet_list(x_perp, last_trade_duration, sort_by, sort_type, offset, limit)
Perps - Wallet List



### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_perp** | Option<**String**> | Specify the perpetuals exchange. Currently supports hyperliquid. |  |[default to hyperliquid]
**last_trade_duration** | Option<**String**> |  |  |[default to all]
**sort_by** | Option<**String**> |  |  |[default to total_pnl]
**sort_type** | Option<**String**> | Specify the sort order. |  |[default to desc]
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 10]

### Return type

[**models::PerpWalletListResponse**](PerpWalletListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_perps_v1_wallet_open_positions

> models::PerpWalletOpenPositionsResponse get_perps_v1_wallet_open_positions(wallet, x_perp)
Perps - Wallet Open Positions



### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The address of the wallet. | [required] |
**x_perp** | Option<**String**> | Specify the perpetuals exchange. Currently supports hyperliquid. |  |[default to hyperliquid]

### Return type

[**models::PerpWalletOpenPositionsResponse**](PerpWalletOpenPositionsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_perps_v1_wallet_overview

> models::PerpWalletOverviewResponse get_perps_v1_wallet_overview(wallet, x_perp)
Perps - Wallet Overview



### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The address of the wallet. | [required] |
**x_perp** | Option<**String**> | Specify the perpetuals exchange. Currently supports hyperliquid. |  |[default to hyperliquid]

### Return type

[**models::PerpWalletOverviewResponse**](PerpWalletOverviewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

