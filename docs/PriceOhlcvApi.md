# \PriceOhlcvApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_historical_price_unix**](PriceOhlcvApi.md#get_defi_historical_price_unix) | **GET** /defi/historical_price_unix | Price - Historical by unix time
[**get_defi_history_price**](PriceOhlcvApi.md#get_defi_history_price) | **GET** /defi/history_price | Price - Historical
[**get_defi_multi_price**](PriceOhlcvApi.md#get_defi_multi_price) | **GET** /defi/multi_price | Price - Multiple
[**get_defi_ohlcv**](PriceOhlcvApi.md#get_defi_ohlcv) | **GET** /defi/ohlcv | OHLCV
[**get_defi_ohlcv_base_quote**](PriceOhlcvApi.md#get_defi_ohlcv_base_quote) | **GET** /defi/ohlcv/base_quote | OHLCV - Base/Quote
[**get_defi_ohlcv_pair**](PriceOhlcvApi.md#get_defi_ohlcv_pair) | **GET** /defi/ohlcv/pair | OHLCV - Pair
[**get_defi_price**](PriceOhlcvApi.md#get_defi_price) | **GET** /defi/price | Price
[**get_defi_price_volume_single**](PriceOhlcvApi.md#get_defi_price_volume_single) | **GET** /defi/price_volume/single | Price Volume - Single
[**get_defi_v3_liquidity_history_token**](PriceOhlcvApi.md#get_defi_v3_liquidity_history_token) | **GET** /defi/v3/liquidity/history/token | Liquidity History - Token
[**get_defi_v3_liquidity_ohlc_pair**](PriceOhlcvApi.md#get_defi_v3_liquidity_ohlc_pair) | **GET** /defi/v3/liquidity/ohlc/pair | Liquidity OHLC - Pair
[**get_defi_v3_liquidity_ohlc_token**](PriceOhlcvApi.md#get_defi_v3_liquidity_ohlc_token) | **GET** /defi/v3/liquidity/ohlc/token | Liquidity OHLC - Token
[**get_defi_v3_ohlcv**](PriceOhlcvApi.md#get_defi_v3_ohlcv) | **GET** /defi/v3/ohlcv | OHLCV V3
[**get_defi_v3_ohlcv_pair**](PriceOhlcvApi.md#get_defi_v3_ohlcv_pair) | **GET** /defi/v3/ohlcv/pair | OHLCV V3 - Pair
[**post_defi_multi_price**](PriceOhlcvApi.md#post_defi_multi_price) | **POST** /defi/multi_price | Price - Multiple
[**post_defi_price_volume_multi**](PriceOhlcvApi.md#post_defi_price_volume_multi) | **POST** /defi/price_volume/multi | Price Volume - Multi
[**post_defi_v3_liquidity_latest_token**](PriceOhlcvApi.md#post_defi_v3_liquidity_latest_token) | **POST** /defi/v3/liquidity/latest/token | Liquidity Latest - Token



## get_defi_historical_price_unix

> models::DefiHistoryPriceUnixResponse get_defi_historical_price_unix(address, x_chain, unixtime, ui_amount_mode)
Price - Historical by unix time

Retrieve historical price by unix timestamp.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**unixtime** | Option<**i32**> |  |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiHistoryPriceUnixResponse**](DefiHistoryPriceUnixResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_history_price

> models::DefiHistoryPriceResponse get_defi_history_price(address, address_type, r#type, time_from, time_to, x_chain, ui_amount_mode)
Price - Historical

Retrieve historical price line chart of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**address_type** | **String** |  | [required] |
**r#type** | **String** | OHLCV time frame. | [required] |
**time_from** | **i32** | Specify the start time using unix timestamps in seconds | [required] |
**time_to** | **i32** | Specify the end time using unix timestamps in seconds | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiHistoryPriceResponse**](DefiHistoryPriceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_multi_price

> models::DefiMultiPriceResponse get_defi_multi_price(list_address, x_chain, check_liquidity, include_liquidity, ui_amount_mode)
Price - Multiple

Retrieve the latest price information for multiple tokens. Maximum 100 tokens

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**list_address** | **String** | A list of token addresses in string separated by commas (,) | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**check_liquidity** | Option<**f64**> | Specify the liquidity value to check. |  |
**include_liquidity** | Option<**bool**> | Specify whether to include liquidity in the response. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiMultiPriceResponse**](DefiMultiPriceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_ohlcv

> models::DefiOhlcvResponse get_defi_ohlcv(address, r#type, time_from, time_to, x_chain, currency, chart_type, ui_amount_mode)
OHLCV

Retrieve candlestick data in OHLCV format of a specified token. Maximum 1000 records.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**r#type** | **String** | OHLCV time frame. | [required] |
**time_from** | **i32** | Specify the start time using unix timestamps in seconds | [required] |
**time_to** | **i32** | Specify the end time using unix timestamps in seconds | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**currency** | Option<**String**> | Currency in which OHLCV data is presented. Choose between usd or native token. |  |[default to usd]
**chart_type** | Option<**String**> | Display OHLC as token price or market cap. mcap mode only applies to token OHLCV on Solana and falls back to price if supply is unavailable. Default: price |  |[default to price]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiOhlcvResponse**](DefiOhlcvResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_ohlcv_base_quote

> models::DefiOhlcvBaseQuoteResponse get_defi_ohlcv_base_quote(base_address, quote_address, r#type, time_from, time_to, x_chain, ui_amount_mode)
OHLCV - Base/Quote

Retrieve candlestick data in OHLCV format of a specified base-quote pair. Maximum 1000 records.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**base_address** | **String** | The address of the base token. | [required] |
**quote_address** | **String** | The address of the quote token. | [required] |
**r#type** | **String** | OHLCV time frame. | [required] |
**time_from** | **i32** | Specify the start time using unix timestamps in seconds | [required] |
**time_to** | **i32** | Specify the end time using unix timestamps in seconds | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiOhlcvBaseQuoteResponse**](DefiOhlcvBaseQuoteResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_ohlcv_pair

> models::DefiOhlcvPairResponse get_defi_ohlcv_pair(address, r#type, time_from, time_to, x_chain)
OHLCV - Pair

Retrieve candlestick data in OHLCV format of a specified pair. Maximum 1000 records.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of a pair contract | [required] |
**r#type** | **String** | OHLCV time frame. | [required] |
**time_from** | **i32** | Specify the start time using unix timestamps in seconds | [required] |
**time_to** | **i32** | Specify the end time using unix timestamps in seconds | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]

### Return type

[**models::DefiOhlcvPairResponse**](DefiOhlcvPairResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_price

> models::DefiPriceResponse get_defi_price(address, x_chain, check_liquidity, include_liquidity, ui_amount_mode)
Price

Retrieve the latest price information for a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**check_liquidity** | Option<**f64**> | Specify the liquidity value to check. |  |
**include_liquidity** | Option<**bool**> | Specify whether to include liquidity in the response. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiPriceResponse**](DefiPriceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_price_volume_single

> models::DefiPriceVolumeSingleResponse get_defi_price_volume_single(address, r#type, x_chain, ui_amount_mode)
Price Volume - Single

Retrieve price and volume updates of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**r#type** | **String** | Time frame/interval. | [required] |[default to 24h]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiPriceVolumeSingleResponse**](DefiPriceVolumeSingleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_liquidity_history_token

> models::DefiLiquidityHistoryTokenResponse get_defi_v3_liquidity_history_token(address, x_chain, resolution, time, direction, count)
Liquidity History - Token

A historical liquidity time-series API for Solana tokens, returning snapshot liquidity data from the open value of each liquidity candle. Supports 1m, 4h, and 1D resolutions. Maximum 100 records.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**resolution** | Option<**String**> | Liquidity candle resolution. |  |[default to 1m]
**time** | Option<**i32**> | Unix timestamp in seconds used as the anchor time for the liquidity candle window. Defaults to the latest available candle. |  |
**direction** | Option<**String**> | Direction to query candles from the anchor time. Use back for older candles and forward for newer candles. |  |[default to back]
**count** | Option<**i32**> | Maximum number of liquidity candles returned. Defaults to 100 and is capped at 100. |  |[default to 100]

### Return type

[**models::DefiLiquidityHistoryTokenResponse**](DefiLiquidityHistoryTokenResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_liquidity_ohlc_pair

> models::DefiLiquidityOhlcPairResponse get_defi_v3_liquidity_ohlc_pair(address, x_chain, time, direction, count)
Liquidity OHLC - Pair

A historical liquidity time-series API for Solana pools, converting raw on-chain pool states into OHLC data for TVL, token balances, and USD-denominated liquidity. It enables TradingView-style liquidity charting, deep liquidity analytics, pool-level liquidity provider tracking, abnormal liquidity event detection, manipulation and rug-risk surveillance, and quantitative backtesting of liquidity-driven strategies. Unlike traditional APIs limited to current snapshots or price/volume data, this dataset reveals the full historical evolution of pool liquidity structure over time, unlocking a new analytical layer for DeFi market intelligence and risk modeling. Maximum 100 records.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of a pair contract | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**time** | Option<**i32**> | Unix timestamp in seconds used as the anchor time for the liquidity candle window. Defaults to the latest available candle. |  |
**direction** | Option<**String**> | Direction to query candles from the anchor time. Use back for older candles and forward for newer candles. |  |[default to back]
**count** | Option<**i32**> | Maximum number of liquidity candles returned. Defaults to 100 and is capped at 100. |  |[default to 100]

### Return type

[**models::DefiLiquidityOhlcPairResponse**](DefiLiquidityOhlcPairResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_liquidity_ohlc_token

> models::DefiLiquidityOhlcTokenResponse get_defi_v3_liquidity_ohlc_token(address, x_chain, resolution, time, direction, count)
Liquidity OHLC - Token

A historical liquidity time-series API for Solana tokens, returning OHLC data for total token liquidity, exit liquidity, and stable liquidity. Supports 1m, 4h, and 1D resolutions. Maximum 100 records.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**resolution** | Option<**String**> | Liquidity candle resolution. |  |[default to 1m]
**time** | Option<**i32**> | Unix timestamp in seconds used as the anchor time for the liquidity candle window. Defaults to the latest available candle. |  |
**direction** | Option<**String**> | Direction to query candles from the anchor time. Use back for older candles and forward for newer candles. |  |[default to back]
**count** | Option<**i32**> | Maximum number of liquidity candles returned. Defaults to 100 and is capped at 100. |  |[default to 100]

### Return type

[**models::DefiLiquidityOhlcTokenResponse**](DefiLiquidityOhlcTokenResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_ohlcv

> models::DefiOhlcvV3Response get_defi_v3_ohlcv(address, r#type, time_from, time_to, x_chain, currency, chart_type, ui_amount_mode, mode, count_limit, padding, outlier)
OHLCV V3

Retrieve candlestick data in OHLCV format of a specified token. Maximum 5000 records. Compared to v1: Added 1s, 15s, and 30s intervals and no candle padding

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**r#type** | **String** | OHLCV V3 time frame. | [required] |
**time_from** | **i32** | Specify the start time using unix timestamps in seconds | [required] |
**time_to** | **i32** | Specify the end time using unix timestamps in seconds | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**currency** | Option<**String**> | Currency in which OHLCV data is presented. Choose between usd or native token. |  |[default to usd]
**chart_type** | Option<**String**> | Display OHLC as token price or market cap. mcap mode only applies to token OHLCV on Solana and falls back to price if supply is unavailable. Default: price |  |[default to price]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]
**mode** | Option<**String**> | Select either range (time range) or count (number of candles). If mode is count, time_from and time_to params must exist but not both. Default: range |  |
**count_limit** | Option<**i32**> | Specify the maximum candles returned. Only used with mode \"count\". Default: 5000 |  |
**padding** | Option<**bool**> | Indicate whether to use padding on empty candles. Default: false |  |
**outlier** | Option<**bool**> | Indicate whether to allow outliers exist in the results. Default: true |  |

### Return type

[**models::DefiOhlcvV3Response**](DefiOhlcvV3Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_ohlcv_pair

> models::DefiOhlcvPairV3Response get_defi_v3_ohlcv_pair(address, r#type, time_from, time_to, x_chain, mode, count_limit, padding, outlier, inversion)
OHLCV V3 - Pair

Retrieve candlestick data in OHLCV format of a specified pair. Maximum 5000 records. Compared to v1: Added 1s, 15s, and 30s intervals and no candle padding

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of a pair contract | [required] |
**r#type** | **String** | OHLCV V3 time frame. | [required] |
**time_from** | **i32** | Specify the start time using unix timestamps in seconds | [required] |
**time_to** | **i32** | Specify the end time using unix timestamps in seconds | [required] |
**x_chain** | Option<**String**> | Solana, Base, BSC, Ethereum, Monad, Fogo, Mantle, Hyperevm, Megaeth, Robinhood  network. |  |[default to solana]
**mode** | Option<**String**> | Select either range (time range) or count (number of candles). If mode is count, time_from and time_to params must exist but not both. Default: range |  |
**count_limit** | Option<**i32**> | Specify the maximum candles returned. Only used with mode \"count\". Default: 5000 |  |
**padding** | Option<**bool**> | Indicate whether to use padding on empty candles. Default: false |  |
**outlier** | Option<**bool**> | Indicate whether to allow outliers exist in the results. Default: true |  |
**inversion** | Option<**bool**> | Indicate whether to invert the base/quote on pair. Default: false |  |

### Return type

[**models::DefiOhlcvPairV3Response**](DefiOhlcvPairV3Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_defi_multi_price

> models::DefiMultiPriceResponse post_defi_multi_price(multi_price_body, x_chain, check_liquidity, include_liquidity, ui_amount_mode)
Price - Multiple

Retrieve the latest price information for multiple tokens. Maximum 100 tokens

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**multi_price_body** | [**MultiPriceBody**](MultiPriceBody.md) |  | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**check_liquidity** | Option<**f64**> | Specify the liquidity value to check. |  |
**include_liquidity** | Option<**bool**> | Specify whether to include liquidity in the response. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiMultiPriceResponse**](DefiMultiPriceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_defi_price_volume_multi

> models::DefiPriceVolumeMultiResponse post_defi_price_volume_multi(multi_price_volume_body, x_chain, ui_amount_mode)
Price Volume - Multi

Retrieve price and volume updates of multiple tokens. Maximum 50 tokens.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**multi_price_volume_body** | [**MultiPriceVolumeBody**](MultiPriceVolumeBody.md) |  | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to raw]

### Return type

[**models::DefiPriceVolumeMultiResponse**](DefiPriceVolumeMultiResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_defi_v3_liquidity_latest_token

> models::DefiLatestTokenLiquidityResponse post_defi_v3_liquidity_latest_token(latest_token_liquidity_body, x_chain)
Liquidity Latest - Token

Retrieve the latest total, exit, and stable liquidity with the latest price for Solana token addresses. Lite packages can request one address. Starter and higher packages can request up to 100 addresses.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**latest_token_liquidity_body** | [**LatestTokenLiquidityBody**](LatestTokenLiquidityBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::DefiLatestTokenLiquidityResponse**](DefiLatestTokenLiquidityResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

