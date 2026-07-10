# \HolderApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_v3_token_holder**](HolderApi.md#get_defi_v3_token_holder) | **GET** /defi/v3/token/holder | Token - Holder
[**get_holder_v1_distribution**](HolderApi.md#get_holder_v1_distribution) | **GET** /holder/v1/distribution | Token - Holder Distribution
[**get_token_v1_chart_tag_holdings**](HolderApi.md#get_token_v1_chart_tag_holdings) | **GET** /token/v1/chart/tag-holdings | Token - Tag Holdings Chart
[**get_token_v1_first_buyers**](HolderApi.md#get_token_v1_first_buyers) | **GET** /token/v1/first-buyers | Token - First Buyers
[**get_token_v1_holder_chart**](HolderApi.md#get_token_v1_holder_chart) | **GET** /token/v1/holder/chart | Token - Holder Chart
[**get_token_v1_holder_positions**](HolderApi.md#get_token_v1_holder_positions) | **GET** /token/v1/holder-positions | Token - Holder Positions
[**get_token_v1_holder_profile**](HolderApi.md#get_token_v1_holder_profile) | **GET** /token/v1/holder-profile | Token - Holder Profile
[**post_token_v1_holder_batch**](HolderApi.md#post_token_v1_holder_batch) | **POST** /token/v1/holder/batch | Token - Holder (Batch)



## get_defi_v3_token_holder

> models::DefiTokenHolderResponse get_defi_v3_token_holder(address, x_chain, offset, limit, ui_amount_mode)
Token - Holder

Retrieve a list of top holders of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenHolderResponse**](DefiTokenHolderResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_holder_v1_distribution

> models::TokenHolderDistributionResponse get_holder_v1_distribution(token_address, x_chain, address_type, mode, top_n, min_percent, max_percent, include_list, offset, limit)
Token - Holder Distribution

Retrieve distribution statistics for token holders based on their share of the total supply. Set include_list=true to return the wallet list for the specified range.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token contract address. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**address_type** | Option<**String**> | Return holder distribution by wallet or token account address. |  |[default to wallet]
**mode** | Option<**String**> | Holder filter mode (percent = by supply % range, top = top holders by supply %). |  |[default to top]
**top_n** | Option<**i32**> | Number of top holders to return (used only when mode = top). |  |[default to 10]
**min_percent** | Option<**f64**> | Minimum % of total supply a holder must have (used only when mode = percent). |  |
**max_percent** | Option<**f64**> | Maximum % of total supply a holder can have (used only when mode = percent). |  |
**include_list** | Option<**bool**> | Return holder list (true / false). |  |[default to true]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 50]

### Return type

[**models::TokenHolderDistributionResponse**](TokenHolderDistributionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_token_v1_chart_tag_holdings

> models::ChartTagHoldingsResponse get_token_v1_chart_tag_holdings(token_address, x_chain, chart_type, tag_type, time_from, time_to)
Token - Tag Holdings Chart

Retrieve timestamped holder and holding data grouped by Solana holder tag type. Each tag returns up to 100 chart points.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token contract address. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**chart_type** | Option<**String**> | Chart interval: 1d, 1h, 1m. |  |[default to 1d]
**tag_type** | Option<**String**> | Comma-separated holder tag types. Omit to return all supported tag types: bundler, sniper. |  |
**time_from** | Option<**i32**> | Start time using unix timestamp in seconds. Defaults to 3 months before the current time. |  |
**time_to** | Option<**i32**> | End time using unix timestamp in seconds. Defaults to the current time. |  |

### Return type

[**models::ChartTagHoldingsResponse**](ChartTagHoldingsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_token_v1_first_buyers

> models::TokenFirstBuyersResponse get_token_v1_first_buyers(token_address, x_chain, offset, limit)
Token - First Buyers

Identify the earliest buyers of a token and see whether they are still holding, added more, or have sold — useful for spotting early conviction, smart money, and potential insiders. Returns up to the top 1000 first buyers, paginated via offset and limit (offset + limit <= 1000).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token mint address | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. Make sure offset + limit <= 1000. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. Make sure offset + limit <= 1000. |  |[default to 70]

### Return type

[**models::TokenFirstBuyersResponse**](TokenFirstBuyersResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_token_v1_holder_chart

> models::CommonResponseType get_token_v1_holder_chart(token_address, x_chain, chart_type, from, to, mode, percent_mode, count)
Token - Holder Chart

Retrieve timestamped holder-count data points for visualizing a Solana token’s holder trends with configurable intervals, filters, and chart modes.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | The address of a token. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**chart_type** | Option<**String**> | A list chart holder type: 1d, 1h, 1m, 1s.                          Note: 1s chart type only supports data within the last 3 days. |  |[default to 1h]
**from** | Option<**i32**> | Specify the start time using unix timestamps in seconds |  |
**to** | Option<**i32**> | Specify the end time using unix timestamps in seconds |  |
**mode** | Option<**String**> | Controls how chart data is handled:                          - 'padding' fills missing timestamps to maintain continuity                          - 'no_fill' returns only timestamps where values change |  |[default to padding]
**percent_mode** | Option<**String**> | Defines how percentage change is calculated for a timestamp compared to the first or last record in the dataset (beginning = compare with first record, previous = compare with previous/last record). |  |[default to beginning]
**count** | Option<**i32**> | Limit the number of records returned. |  |[default to 20]

### Return type

[**models::CommonResponseType**](CommonResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_token_v1_holder_positions

> models::TokenHolderPositionResponse get_token_v1_holder_positions(token_address, x_chain, labels, sort_by, order_type, ui_amount_mode, include_zero_balance, offset, limit)
Token - Holder Positions

Retrieve a paginated list of wallet positions for a specified token, filtered by holder tags. Returns per-wallet trading data including PnL, volumes, and associated labels.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token mint address | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**labels** | Option<**String**> | Comma-separated list of holder tags (`bundler`, `sniper`, `insider`, `dev`, `smart_trader`) to filter by. Default: bundler |  |
**sort_by** | Option<**String**> | Field to sort by. Default: amount |  |[default to amount]
**order_type** | Option<**String**> | Sort direction. Default: desc |  |[default to desc]
**ui_amount_mode** | Option<**String**> | Display mode for token amounts. Default: raw |  |[default to raw]
**include_zero_balance** | Option<**bool**> | Include wallets that have traded the token but no longer hold it (zero balance). Default: true |  |[default to true]
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 50]

### Return type

[**models::TokenHolderPositionResponse**](TokenHolderPositionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_token_v1_holder_profile

> models::TokenHolderProfileResponse get_token_v1_holder_profile(token_address, x_chain, interval, ui_amount_mode, include_zero_balance)
Token - Holder Profile

Retrieve holder profile summary for a specified token, including token market data, holder summary, and breakdown by holder tags (bundler, sniper, insider, dev, smart_trader).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token mint address | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**interval** | Option<**String**> | Time interval for volume data. Default: 1h |  |[default to 1h]
**ui_amount_mode** | Option<**String**> | Display mode for token amounts. Default: raw |  |[default to raw]
**include_zero_balance** | Option<**bool**> | Include wallets that have traded the token but no longer hold it (zero balance). Default: true |  |[default to true]

### Return type

[**models::TokenHolderProfileResponse**](TokenHolderProfileResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_token_v1_holder_batch

> models::CommonResponseType post_token_v1_holder_batch(token_holder_batch_body, x_chain, ui_amount_mode)
Token - Holder (Batch)

Retrieve the token balance held by a list of wallet owners.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_holder_batch_body** | [**TokenHolderBatchBody**](TokenHolderBatchBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::CommonResponseType**](CommonResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

