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
[**get_token_v1_wallet_tags_tracker**](HolderApi.md#get_token_v1_wallet_tags_tracker) | **GET** /token/v1/wallet-tags-tracker | Token - Wallet Tags Tracker
[**get_token_v1_wallet_tags_tracker_details**](HolderApi.md#get_token_v1_wallet_tags_tracker_details) | **GET** /token/v1/wallet-tags-tracker/details | Token - Wallet Tags Tracker Details
[**post_token_v1_holder_batch**](HolderApi.md#post_token_v1_holder_batch) | **POST** /token/v1/holder/batch | Token - Holder (Batch)



## get_defi_v3_token_holder

> models::DefiTokenHolderResponse get_defi_v3_token_holder(address, x_chain, offset, limit, mode, get_holder_infos, ui_amount_mode)
Token - Holder

Retrieve top holders of a Solana token. By default, results are returned per token account. Set mode=wallet to group token accounts by owner wallet and include wallet-level holder stats.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]
**mode** | Option<**String**> | Solana only. `token_account` returns one item per token account and keeps the legacy response. `wallet` groups token accounts by owner wallet and returns wallet-level holder stats. |  |[default to token_account]
**get_holder_infos** | Option<**bool**> | Solana only. Only available when mode=wallet. When true, the response includes netWorth, solBalance, and funding for each holder. This may make the response slightly slower than when disabled. |  |[default to false]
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
**tag_type** | Option<[**Vec<String>**](String.md)> | Comma-separated holder tag types. Omit to return all supported tag types. |  |[default to [bundler, sniper]]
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

> models::TokenHolderChartResponse get_token_v1_holder_chart(token_address, x_chain, chart_type, from, to, mode, percent_mode, count)
Token - Holder Chart

Retrieve timestamped holder-count data points for visualizing a Solana token’s holder trends with configurable intervals, filters, and chart modes.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token mint address. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**chart_type** | Option<**String**> | Holder-count chart interval. Supported values: 1d, 1h, 1m, 1s. Note: 1s chart type only supports data within the last 3 days. |  |[default to 1h]
**from** | Option<**i32**> | Start time for the chart as a unix timestamp in seconds. |  |
**to** | Option<**i32**> | End time for the chart as a unix timestamp in seconds. |  |
**mode** | Option<**String**> | Controls how chart data is handled. padding fills missing timestamps to maintain continuity; no_fill returns only timestamps where values change. |  |[default to padding]
**percent_mode** | Option<**String**> | Defines how holder-count percentage change is calculated. beginning compares each point with the first record; previous compares each point with the previous record. |  |[default to beginning]
**count** | Option<**i32**> | Maximum number of chart points to return. |  |[default to 20]

### Return type

[**models::TokenHolderChartResponse**](TokenHolderChartResponse.md)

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
**labels** | Option<[**Vec<String>**](String.md)> | Comma-separated list of holder tags to filter by. Default: bundler |  |[default to ["bundler"]]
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

Retrieve holder profile summary for a specified token, including token market data, holder summary, and breakdown by holder tags (bundler, sniper, insider, dev, smart_trader, kol).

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


## get_token_v1_wallet_tags_tracker

> models::TokenWalletTagsTrackerResponse get_token_v1_wallet_tags_tracker(token_address, time_from, x_chain, time_to, time_frame, tags, top_10_holder, include_tag_combinations)
Token - Wallet Tags Tracker

Track how tagged wallets trade a token over time. Returns buy/sell volume, distinct wallet counts, and transaction counts bucketed by interval, so you can see when developers took profit, whether snipers exited or held, and how smart money timed entries relative to price.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token mint address | [required] |
**time_from** | **i32** | Start of the range, as a unix timestamp in seconds. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**time_to** | Option<**i32**> | End of the range, as a unix timestamp in seconds. Defaults to now. Must be greater than time_from, and within the time_frame's maximum range. |  |
**time_frame** | Option<**String**> | Size of each time bucket. |  |[default to 1D]
**tags** | Option<[**Vec<String>**](String.md)> | Comma-separated wallet tags to restrict the response to. Defaults to all supported tags. Also narrows which keys appear in tag_combinations. |  |
**top_10_holder** | Option<**bool**> | Set to true to include the top_10_holder series. |  |[default to false]
**include_tag_combinations** | Option<**bool**> | Set to true to include the tag_combinations block, the only block whose keys are safe to sum. |  |[default to false]

### Return type

[**models::TokenWalletTagsTrackerResponse**](TokenWalletTagsTrackerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_token_v1_wallet_tags_tracker_details

> models::TokenWalletTagsTrackerDetailsResponse get_token_v1_wallet_tags_tracker_details(token_address, time_from, time_frame, x_chain, time_to, tags, wallets, min_volume_usd, top_10_holder, limit_wallet, limit_bucket)
Token - Wallet Tags Tracker Details

Drill into the Wallet Tags Tracker: for each time bucket, list the individual tagged wallets that traded, with their per-wallet buy/sell volume and transaction counts. Use it to see exactly which developers, snipers, or smart-money wallets were active in a given candle.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | Token mint address | [required] |
**time_from** | **i32** | Start of the range, as a unix timestamp in seconds. | [required] |
**time_frame** | **String** | Size of each time bucket. Must match the bucket the drilldown is read against. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**time_to** | Option<**i32**> | End of the range, as a unix timestamp in seconds. Defaults to now. Must be greater than time_from, and within the time_frame's maximum range. |  |
**tags** | Option<[**Vec<String>**](String.md)> | Comma-separated wallet tags to restrict the response to. Defaults to all supported tags. |  |
**wallets** | Option<[**Vec<String>**](String.md)> | Comma-separated wallet addresses to restrict the response to. Up to 50 addresses. |  |
**min_volume_usd** | Option<**f64**> | Only include wallets whose USD volume in a bucket is at least this value. |  |[default to 0]
**top_10_holder** | Option<**bool**> | Set to true to flag wallets that are among the token's top 10 holders (is_top_10_holder). |  |[default to false]
**limit_wallet** | Option<**i32**> | Max wallets returned per bucket, ordered by USD volume descending. 1-50. |  |[default to 10]
**limit_bucket** | Option<**i32**> | Max time buckets returned. 1-300. Use next_time_from to page beyond this. |  |[default to 300]

### Return type

[**models::TokenWalletTagsTrackerDetailsResponse**](TokenWalletTagsTrackerDetailsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_token_v1_holder_batch

> models::TokenHolderBatchResponse post_token_v1_holder_batch(token_holder_batch_body, x_chain, ui_amount_mode)
Token - Holder (Batch)

Retrieve the token balance held by a list of wallet owners.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_holder_batch_body** | [**TokenHolderBatchBody**](TokenHolderBatchBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TokenHolderBatchResponse**](TokenHolderBatchResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

