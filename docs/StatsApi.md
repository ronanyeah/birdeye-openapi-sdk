# \StatsApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_token_overview**](StatsApi.md#get_defi_token_overview) | **GET** /defi/token_overview | Token - Overview
[**get_defi_v3_pair_overview_multiple**](StatsApi.md#get_defi_v3_pair_overview_multiple) | **GET** /defi/v3/pair/overview/multiple | Pair - Pair Overview (Multiple)
[**get_defi_v3_pair_overview_single**](StatsApi.md#get_defi_v3_pair_overview_single) | **GET** /defi/v3/pair/overview/single | Pair - Pair Overview (Single)
[**get_defi_v3_price_stats_single**](StatsApi.md#get_defi_v3_price_stats_single) | **GET** /defi/v3/price/stats/single | Price stats (Single)
[**get_defi_v3_token_exit_liquidity**](StatsApi.md#get_defi_v3_token_exit_liquidity) | **GET** /defi/v3/token/exit-liquidity | Token - Liquidity (Single)
[**get_defi_v3_token_exit_liquidity_multiple**](StatsApi.md#get_defi_v3_token_exit_liquidity_multiple) | **GET** /defi/v3/token/exit-liquidity/multiple | Token - Liquidity (Multiple)
[**get_defi_v3_token_market_data**](StatsApi.md#get_defi_v3_token_market_data) | **GET** /defi/v3/token/market-data | Token - Market Data (Single)
[**get_defi_v3_token_market_data_multiple**](StatsApi.md#get_defi_v3_token_market_data_multiple) | **GET** /defi/v3/token/market-data/multiple | Token - Market Data (Multiple)
[**get_defi_v3_token_meta_data_multiple**](StatsApi.md#get_defi_v3_token_meta_data_multiple) | **GET** /defi/v3/token/meta-data/multiple | Token - Metadata (Multiple)
[**get_defi_v3_token_meta_data_single**](StatsApi.md#get_defi_v3_token_meta_data_single) | **GET** /defi/v3/token/meta-data/single | Token - Metadata (Single)
[**get_defi_v3_token_trade_data_multiple**](StatsApi.md#get_defi_v3_token_trade_data_multiple) | **GET** /defi/v3/token/trade-data/multiple | Token - Trade Data (Multiple)
[**get_defi_v3_token_trade_data_single**](StatsApi.md#get_defi_v3_token_trade_data_single) | **GET** /defi/v3/token/trade-data/single | Token - Trade Data (Single)
[**post_defi_v3_price_stats_multiple**](StatsApi.md#post_defi_v3_price_stats_multiple) | **POST** /defi/v3/price/stats/multiple | Price stats (Multiple)



## get_defi_token_overview

> models::DefiTokenOverviewResponse get_defi_token_overview(address, x_chain, frames, ui_amount_mode)
Token - Overview

Retrieve stats of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**frames** | Option<**String**> | A list of custom time intervals separated by comma (,). Users can pass up to 8 intervals. Rules: - Minute intervals: from 1m up to 1440m (e.g. 1m,15m,16m,17m,89m,90m,92m,1440m ...). - Second intervals: must be multiples of 5s, from 5s up to 3600s (e.g. 5s,10s,15s,90s,3600s   ...). - Hours intervals: only support (1h 2h 4h 8h 24h)  |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenOverviewResponse**](DefiTokenOverviewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_pair_overview_multiple

> models::PairOverviewMultipleResponse get_defi_v3_pair_overview_multiple(list_address, x_chain, ui_amount_mode)
Pair - Pair Overview (Multiple)

Retrieve stats of multiple pairs. Maximum 20 addresses.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address** | **String** | A list of pair contract addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | SVM networks only. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::PairOverviewMultipleResponse**](PairOverviewMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_pair_overview_single

> models::PairOverviewSingleResponse get_defi_v3_pair_overview_single(address, x_chain, ui_amount_mode)
Pair - Pair Overview (Single)

Retrieve stats of a specified pair.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of a pair contract | [required] |
**x_chain** | Option<**String**> | SVM networks only. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::PairOverviewSingleResponse**](PairOverviewSingleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_price_stats_single

> models::DefiPriceStatsResponse get_defi_v3_price_stats_single(address, x_chain, list_timeframe, ui_amount_mode)
Price stats (Single)

Get the price stats (current price, high/low, percentage change) by time frame for one token

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**list_timeframe** | Option<**String**> | A list of time frames seprated by comma (,). List of supported time frames: 1m, 5m, 30m, 1h, 2h, 4h, 8h, 24h, 2d, 3d, 7d |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiPriceStatsResponse**](DefiPriceStatsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_exit_liquidity

> models::DefiTokenExitLiquidityResponse get_defi_v3_token_exit_liquidity(address, x_chain)
Token - Liquidity (Single)

Provides a liquidity value based on USD, native tokens, and other high-liquidity assets to confirm on-chain pools have real liquidity prior to user trades.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Base network only. |  |[default to base]

### Return type

[**models::DefiTokenExitLiquidityResponse**](DefiTokenExitLiquidityResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_exit_liquidity_multiple

> models::DefiTokenExitLiquidityMultipleResponse get_defi_v3_token_exit_liquidity_multiple(list_address, x_chain)
Token - Liquidity (Multiple)

Provides multiple tokens' liquidity value based on USD, native tokens, and other high-liquidity assets to confirm on-chain pools have real liquidity prior to user trades. Maximum 50 addresses.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address** | **String** | A list of token addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | Base network only. |  |[default to base]

### Return type

[**models::DefiTokenExitLiquidityMultipleResponse**](DefiTokenExitLiquidityMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_market_data

> models::DefiTokenMarketDataSingleResponse get_defi_v3_token_market_data(address, x_chain, ui_amount_mode)
Token - Market Data (Single)

Retrieve market data of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenMarketDataSingleResponse**](DefiTokenMarketDataSingleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_market_data_multiple

> models::DefiTokenMarketDataMultipleResponse get_defi_v3_token_market_data_multiple(list_address, x_chain, ui_amount_mode)
Token - Market Data (Multiple)

Retrieve market data of multiple tokens. Maximum 20 addresses.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address** | **String** | A list of token addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenMarketDataMultipleResponse**](DefiTokenMarketDataMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_meta_data_multiple

> models::DefiTokenMetadataMultipleResponse get_defi_v3_token_meta_data_multiple(list_address, x_chain)
Token - Metadata (Multiple)

Retrieve metadata of multiple tokens. Maximum 50 addresses.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address** | **String** | A list of token addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]

### Return type

[**models::DefiTokenMetadataMultipleResponse**](DefiTokenMetadataMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_meta_data_single

> models::DefiTokenMetadataSingleResponse get_defi_v3_token_meta_data_single(address, x_chain)
Token - Metadata (Single)

Retrieve metadata of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]

### Return type

[**models::DefiTokenMetadataSingleResponse**](DefiTokenMetadataSingleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_trade_data_multiple

> models::DefiTokenTradeDataMultipleResponse get_defi_v3_token_trade_data_multiple(list_address, x_chain, frames, ui_amount_mode)
Token - Trade Data (Multiple)

Retrieve trade data of multiple tokens. Maximum 20 addresses.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address** | **String** | A list of token addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**frames** | Option<**String**> | A list of custom time intervals separated by comma (,). Users can pass up to 8 intervals. Rules: - Minute intervals: from 1m up to 1440m (e.g. 1m,15m,16m,17m,89m,90m,92m,1440m ...). - Second intervals: must be multiples of 5s, from 5s up to 3600s (e.g. 5s,10s,15s,90s,3600s   ...). - Hours intervals: only support (1h 2h 4h 8h 24h)  |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenTradeDataMultipleResponse**](DefiTokenTradeDataMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_trade_data_single

> models::DefiTokenTradeDataSingleResponse get_defi_v3_token_trade_data_single(address, x_chain, frames, ui_amount_mode)
Token - Trade Data (Single)

Retrieve trade data of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**frames** | Option<**String**> | A list of custom time intervals separated by comma (,). Users can pass up to 8 intervals. Rules: - Minute intervals: from 1m up to 1440m (e.g. 1m,15m,16m,17m,89m,90m,92m,1440m ...). - Second intervals: must be multiples of 5s, from 5s up to 3600s (e.g. 5s,10s,15s,90s,3600s   ...). - Hours intervals: only support (1h 2h 4h 8h 24h)  |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenTradeDataSingleResponse**](DefiTokenTradeDataSingleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_defi_v3_price_stats_multiple

> models::DefiPriceStatsResponse post_defi_v3_price_stats_multiple(list_address_body, x_chain, list_timeframe, ui_amount_mode)
Price stats (Multiple)

Get the price stats (current price, high/low, percentage change) by time frame for multiple tokens. Max to 20 tokens

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address_body** | [**ListAddressBody**](ListAddressBody.md) |  | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**list_timeframe** | Option<**String**> | A list of time frames seprated by comma (,). List of supported time frames: 1m, 5m, 30m, 1h, 2h, 4h, 8h, 24h, 2d, 3d, 7d |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiPriceStatsResponse**](DefiPriceStatsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

