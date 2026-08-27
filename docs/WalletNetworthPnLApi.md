# \WalletNetworthPnLApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_v2_tokens_top_traders**](WalletNetworthPnLApi.md#get_defi_v2_tokens_top_traders) | **GET** /defi/v2/tokens/top_traders | Token - Top traders
[**get_trader_gainers_losers**](WalletNetworthPnLApi.md#get_trader_gainers_losers) | **GET** /trader/gainers-losers | Trader - Gainers/Losers
[**get_v1_wallet_list_supported_chain**](WalletNetworthPnLApi.md#get_v1_wallet_list_supported_chain) | **GET** /v1/wallet/list_supported_chain | Wallet Supported Networks
[**get_v1_wallet_token_list**](WalletNetworthPnLApi.md#get_v1_wallet_token_list) | **GET** /v1/wallet/token_list | Wallet Portfolio (Beta)
[**get_v1_wallet_tx_list**](WalletNetworthPnLApi.md#get_v1_wallet_tx_list) | **GET** /v1/wallet/tx_list | Wallet - Transaction History (Beta)
[**get_wallet_v2_current_net_worth**](WalletNetworthPnLApi.md#get_wallet_v2_current_net_worth) | **GET** /wallet/v2/current-net-worth | Wallet - Portfolio (V2)
[**get_wallet_v2_funded_by**](WalletNetworthPnLApi.md#get_wallet_v2_funded_by) | **GET** /wallet/v2/funded-by | Wallet - Funded by
[**get_wallet_v2_leaderboard**](WalletNetworthPnLApi.md#get_wallet_v2_leaderboard) | **GET** /wallet/v2/leaderboard | Wallet - Leaderboard
[**get_wallet_v2_net_worth**](WalletNetworthPnLApi.md#get_wallet_v2_net_worth) | **GET** /wallet/v2/net-worth | Wallet - Net Worth Chart
[**get_wallet_v2_net_worth_details**](WalletNetworthPnLApi.md#get_wallet_v2_net_worth_details) | **GET** /wallet/v2/net-worth-details | Wallet - Net Worth Details
[**get_wallet_v2_pnl**](WalletNetworthPnLApi.md#get_wallet_v2_pnl) | **GET** /wallet/v2/pnl | Wallet - PnL (Per Token)
[**get_wallet_v2_pnl_chart**](WalletNetworthPnLApi.md#get_wallet_v2_pnl_chart) | **GET** /wallet/v2/pnl/chart | Wallet - PnL Chart
[**get_wallet_v2_pnl_multiple**](WalletNetworthPnLApi.md#get_wallet_v2_pnl_multiple) | **GET** /wallet/v2/pnl/multiple | Wallet - PnL (Per Wallet)
[**get_wallet_v2_pnl_summary**](WalletNetworthPnLApi.md#get_wallet_v2_pnl_summary) | **GET** /wallet/v2/pnl/summary | Wallet - PnL
[**post_wallet_v2_net_worth_summary_multiple**](WalletNetworthPnLApi.md#post_wallet_v2_net_worth_summary_multiple) | **POST** /wallet/v2/net-worth-summary/multiple | Wallet - Current Net Worth Summary (Multiple)
[**post_wallet_v2_pnl_details**](WalletNetworthPnLApi.md#post_wallet_v2_pnl_details) | **POST** /wallet/v2/pnl/details | Wallet - PnL Details
[**post_wallet_v2_tx_first_funded**](WalletNetworthPnLApi.md#post_wallet_v2_tx_first_funded) | **POST** /wallet/v2/tx/first-funded | Wallet - First Tx Funded



## get_defi_v2_tokens_top_traders

> models::DefiTokenTopTradedResponse get_defi_v2_tokens_top_traders(address, time_frame, sort_type, sort_by, x_chain, offset, limit, ui_amount_mode, wallet_tags, get_holders_networth, min_trade, max_trade, min_volume, max_volume, min_volume_usd, max_volume_usd, min_realized_pnl, max_realized_pnl, min_unrealized_pnl, max_unrealized_pnl)
Token - Top traders

Rank the top trader trading a token by volume, trade count, PnL, USD volume, or Solana holder position metrics. On Solana, the response can include wallet tags, current holding stats, average buy/sell prices, first and last trade time, and optional holder net worth and funding details. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**time_frame** | **String** |  | [required] |[default to 24h]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**sort_by** | **String** | Specify the sort field. | [required] |[default to volume]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 10]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]
**wallet_tags** | Option<[**Vec<String>**](String.md)> | Filter Solana traders by wallet tags. Supports comma-separated values. |  |
**get_holders_networth** | Option<**bool**> | Solana only. When true, the response includes netWorth, solBalance, and funding for each trader. This may make the response slightly slower than when disabled. |  |[default to false]
**min_trade** | Option<**f64**> | Filter top traders with trade count greater than or equal to this value. Not supported when sort_by=hold_volume. |  |
**max_trade** | Option<**f64**> | Filter top traders with trade count less than or equal to this value. Not supported when sort_by=hold_volume. |  |
**min_volume** | Option<**f64**> | Filter top traders with token volume greater than or equal to this value. On Solana with ui_amount_mode=scaled, this value uses scaled UI amount. Not supported when sort_by=hold_volume. |  |
**max_volume** | Option<**f64**> | Filter top traders with token volume less than or equal to this value. On Solana with ui_amount_mode=scaled, this value uses scaled UI amount. Not supported when sort_by=hold_volume. |  |
**min_volume_usd** | Option<**f64**> | Filter top traders with USD volume greater than or equal to this value. Not supported when sort_by=hold_volume. |  |
**max_volume_usd** | Option<**f64**> | Filter top traders with USD volume less than or equal to this value. Not supported when sort_by=hold_volume. |  |
**min_realized_pnl** | Option<**f64**> | Filter top traders with realized PnL greater than or equal to this value. Not supported when sort_by=hold_volume. |  |
**max_realized_pnl** | Option<**f64**> | Filter top traders with realized PnL less than or equal to this value. Not supported when sort_by=hold_volume. |  |
**min_unrealized_pnl** | Option<**f64**> | Filter top traders with unrealized PnL greater than or equal to this value. Not supported when sort_by=hold_volume. |  |
**max_unrealized_pnl** | Option<**f64**> | Filter top traders with unrealized PnL less than or equal to this value. Not supported when sort_by=hold_volume. |  |

### Return type

[**models::DefiTokenTopTradedResponse**](DefiTokenTopTradedResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_trader_gainers_losers

> models::TraderGainerLoserResponse get_trader_gainers_losers(r#type, sort_by, sort_type, x_chain, offset, limit)
Trader - Gainers/Losers

Retrieve detailed information about top gainers/losers

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**r#type** | **String** | Specify the type of top gainers/losers. Filter for records with type equal to the specified type. | [required] |[default to 1W]
**sort_by** | **String** | Specify the sort field. | [required] |[default to PnL]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> |  |  |[default to 20]

### Return type

[**models::TraderGainerLoserResponse**](TraderGainerLoserResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_v1_wallet_list_supported_chain

> models::SupportedNetworksResponse get_v1_wallet_list_supported_chain()
Wallet Supported Networks

Retrieve a list of all wallet supported networks.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::SupportedNetworksResponse**](SupportedNetworksResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_v1_wallet_token_list

> models::WalletTokenListResponseSchema get_v1_wallet_token_list(x_chain, wallet, ui_amount_mode)
Wallet Portfolio (Beta)

Retrieve the portfolio of a wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | **String** | A chain name listed in supported networks. | [required] |[default to solana]
**wallet** | **String** | The address of a wallet. | [required] |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::WalletTokenListResponseSchema**](WalletTokenListResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_v1_wallet_tx_list

> models::WalletTxListResponseSchema get_v1_wallet_tx_list(x_chain, wallet, limit, before, ui_amount_mode)
Wallet - Transaction History (Beta)

Retrieve the transaction history of a wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | **String** | A chain name listed in supported networks. | [required] |[default to solana]
**wallet** | **String** | The address of a wallet. | [required] |
**limit** | Option<**i32**> | Limit the number of records returned. |  |[default to 100]
**before** | Option<**String**> | A transaction hash to traverse starting from. Only works with Solana. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::WalletTxListResponseSchema**](WalletTxListResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_current_net_worth

> models::WalletCurrentNetWorthResponseSchema get_wallet_v2_current_net_worth(wallet, sort_type, x_chain, filter_value, sort_by, flags, limit, offset)
Wallet - Portfolio (V2)

Retrieve the portfolio and total asset value of a given wallet address.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The wallet of the account. | [required] |
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**filter_value** | Option<**f64**> | Minimum value threshold; returns tokens with value ≥ this (optional, no default). |  |
**sort_by** | Option<**String**> | Specify the sort field. |  |[default to value]
**flags** | Option<[**Vec<String>**](String.md)> | Modifiers that change result behavior (default: empty; excludes low-liquidity tokens < $100, use include_low_liquidity to include them). |  |
**limit** | Option<**i32**> |  |  |[default to 20]
**offset** | Option<**i32**> | Make sure offset <= 10000 |  |[default to 0]

### Return type

[**models::WalletCurrentNetWorthResponseSchema**](WalletCurrentNetWorthResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_funded_by

> models::WalletFundedByResponseSchema get_wallet_v2_funded_by(wallet, x_chain)
Wallet - Funded by

Retrieve the earliest native SOL funders of a wallet via supported instructions: transfer, balance-changing createAccount, createAccountWithRedeem, UnwrapLamports, and WithdrawExcessLamports.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The wallet of the account. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::WalletFundedByResponseSchema**](WalletFundedByResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_leaderboard

> models::WalletLeaderboardResponseSchema get_wallet_v2_leaderboard(x_chain, from_value, to_value, limit, offset)
Wallet - Leaderboard

  Retrieve the wallet leaderboard sorted by total asset value in descending order.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**from_value** | Option<**f32**> | Minimum total value filter. Defaults to 100,000 and must be greater than or equal to 100,000. |  |[default to 100000]
**to_value** | Option<**f32**> | Maximum total value filter. Must be greater than or equal to 100,000 and greater than from_value. |  |
**limit** | Option<**i32**> |  |  |[default to 20]
**offset** | Option<**i32**> | Make sure offset <= 10000 |  |[default to 0]

### Return type

[**models::WalletLeaderboardResponseSchema**](WalletLeaderboardResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_net_worth

> models::WalletNetWorthHistoryResponseSchema get_wallet_v2_net_worth(wallet, sort_type, x_chain, count, direction, time, r#type)
Wallet - Net Worth Chart

Retrieve the historical net worth (total asset value) of a wallet over time, with daily, hourly granularity.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The wallet of the account. | [required] |
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**count** | Option<**i32**> |  |  |[default to 7]
**direction** | Option<**String**> |  |  |[default to back]
**time** | Option<**String**> | Time get net worth. Default is current time. |  |
**r#type** | Option<**String**> | Time granularity used to group the returned net worth data. Use `1d` for daily data with full historical coverage, or `1h` for hourly data limited to the last 7 days. |  |[default to 1d]

### Return type

[**models::WalletNetWorthHistoryResponseSchema**](WalletNetWorthHistoryResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_net_worth_details

> models::WalletNetWorthDetailResponseSchema get_wallet_v2_net_worth_details(wallet, sort_type, x_chain, time, r#type, limit, offset)
Wallet - Net Worth Details

Retrieve a wallet's total asset value and detailed asset breakdown at a specific point in the past

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The wallet of the account. | [required] |
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**time** | Option<**String**> | Time get net worth. Default is current time. |  |
**r#type** | Option<**String**> | Time granularity used to group the returned net worth data. Use `1d` for daily data with full historical coverage, or `1h` for hourly data limited to the last 7 days. |  |[default to 1d]
**limit** | Option<**i32**> |  |  |[default to 20]
**offset** | Option<**i32**> | Make sure offset <= 10000 |  |[default to 0]

### Return type

[**models::WalletNetWorthDetailResponseSchema**](WalletNetWorthDetailResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_pnl

> models::WalletPnlResponseSchema get_wallet_v2_pnl(wallet, token_addresses, x_chain, pnl_method)
Wallet - PnL (Per Token)

Retrieve all-time trading, holdings, cash flow, PnL, and pricing metrics for each specified token in a given wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The wallet of the account. | [required] |
**token_addresses** | **String** | List of token address. | [required] |
**x_chain** | Option<**String**> | The chain support PNL data. |  |[default to solana]
**pnl_method** | Option<**String**> | PNL calculation method. `wac` (Weighted Average Cost): calculates PNL for each sell against the average cost of the position held at the time of the sell. Buys only re-average the cost of the remaining inventory, and previously realized sell PNL is not affected by later trades. `netcash` (Net Cash): calculates PNL across the full trade history using the spread between cumulative average sell price and cumulative average buy price. The buy average includes all buys and is not reduced by sells, so later buys can change the reported PNL. |  |[default to net_cash]

### Return type

[**models::WalletPnlResponseSchema**](WalletPnlResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_pnl_chart

> models::WalletPnlChartResponseSchema get_wallet_v2_pnl_chart(wallet, x_chain, position_scope, time_from, time_to, pnl_method)
Wallet - PnL Chart

Retrieve the realized PnL chart of a wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The wallet of the account. | [required] |
**x_chain** | Option<**String**> | The chain support PNL data. |  |[default to solana]
**position_scope** | Option<**String**> | Calculation mode for PnL. duration_only calculates PnL only for each selected time bucket. cumulative calculates realized_pnl cumulatively from the start time, while unrealized_pnl is based on the all-time open position. Defaults to duration_only. |  |[default to duration_only]
**time_from** | Option<**String**> | Specify the start time in `YYYY-MM-DD HH:mm:ss` format. Defaults to 100 days before the current time. The time range between time_from and time_to must not exceed 100 days. |  |
**time_to** | Option<**String**> | Specify the start time in `YYYY-MM-DD HH:mm:ss` format. Defaults to the current time. |  |
**pnl_method** | Option<**String**> | PNL calculation method. `wac` (Weighted Average Cost): calculates PNL for each sell against the average cost of the position held at the time of the sell. Buys only re-average the cost of the remaining inventory, and previously realized sell PNL is not affected by later trades. `netcash` (Net Cash): calculates PNL across the full trade history using the spread between cumulative average sell price and cumulative average buy price. The buy average includes all buys and is not reduced by sells, so later buys can change the reported PNL. |  |[default to net_cash]

### Return type

[**models::WalletPnlChartResponseSchema**](WalletPnlChartResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_pnl_multiple

> models::MultipleWalletPnlResponseSchema get_wallet_v2_pnl_multiple(token_address, wallets, x_chain, pnl_method)
Wallet - PnL (Per Wallet)

Retrieve all-time PnL and trading metrics for each specified wallet for a given token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | The address of the token contract. | [required] |
**wallets** | **String** | List of wallet. | [required] |
**x_chain** | Option<**String**> | The chain support PNL data. |  |[default to solana]
**pnl_method** | Option<**String**> | PNL calculation method. `wac` (Weighted Average Cost): calculates PNL for each sell against the average cost of the position held at the time of the sell. Buys only re-average the cost of the remaining inventory, and previously realized sell PNL is not affected by later trades. `netcash` (Net Cash): calculates PNL across the full trade history using the spread between cumulative average sell price and cumulative average buy price. The buy average includes all buys and is not reduced by sells, so later buys can change the reported PNL. |  |[default to net_cash]

### Return type

[**models::MultipleWalletPnlResponseSchema**](MultipleWalletPnlResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_pnl_summary

> models::WalletPnlSummaryResponseSchema get_wallet_v2_pnl_summary(wallet, x_chain, duration, position_scope, pnl_method)
Wallet - PnL

Retrieve a wallet's overall PnL and trading statistics, including trade counts, win rate, cash flow, and realized and unrealized profit.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet** | **String** | The wallet of the account. | [required] |
**x_chain** | Option<**String**> | The chain support PNL data. |  |[default to solana]
**duration** | Option<**String**> | Time period used to aggregate wallet transactions and calculate PnL statistics. |  |[default to all]
**position_scope** | Option<**String**> | Calculation mode for PnL. duration_only calculates PnL only for each selected time bucket. cumulative calculates realized_pnl cumulatively from the start time, while unrealized_pnl is based on the all-time open position. Defaults to duration_only. |  |[default to duration_only]
**pnl_method** | Option<**String**> | PNL calculation method. `wac` (Weighted Average Cost): calculates PNL for each sell against the average cost of the position held at the time of the sell. Buys only re-average the cost of the remaining inventory, and previously realized sell PNL is not affected by later trades. `netcash` (Net Cash): calculates PNL across the full trade history using the spread between cumulative average sell price and cumulative average buy price. The buy average includes all buys and is not reduced by sells, so later buys can change the reported PNL. |  |[default to net_cash]

### Return type

[**models::WalletPnlSummaryResponseSchema**](WalletPnlSummaryResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_wallet_v2_net_worth_summary_multiple

> models::MultipleNetworthSummaryResponseSchema post_wallet_v2_net_worth_summary_multiple(post_wallet_v2_net_worth_summary_multiple_request, x_chain)
Wallet - Current Net Worth Summary (Multiple)

Retrieve the current total asset value of multiple wallets. Maximum 100 wallets per request.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_wallet_v2_net_worth_summary_multiple_request** | [**PostWalletV2NetWorthSummaryMultipleRequest**](PostWalletV2NetWorthSummaryMultipleRequest.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::MultipleNetworthSummaryResponseSchema**](MultipleNetworthSummaryResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_wallet_v2_pnl_details

> models::WalletPnlDetailsResponseSchema post_wallet_v2_pnl_details(post_wallet_v2_pnl_details_request, x_chain)
Wallet - PnL Details

Retrieve a wallet's overall PnL and trading statistics, along with aggregated PnL and trading details for each token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_wallet_v2_pnl_details_request** | [**PostWalletV2PnlDetailsRequest**](PostWalletV2PnlDetailsRequest.md) |  | [required] |
**x_chain** | Option<**String**> | The chain support PNL data. |  |[default to solana]

### Return type

[**models::WalletPnlDetailsResponseSchema**](WalletPnlDetailsResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_wallet_v2_tx_first_funded

> models::WalletTxFirstFundedResponseSchema post_wallet_v2_tx_first_funded(wallet_tx_first_funded_body, x_chain)
Wallet - First Tx Funded

Retrieve the earliest transaction in which the wallet's post-transaction balance differs from its pre-transaction balance.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet_tx_first_funded_body** | [**WalletTxFirstFundedBody**](WalletTxFirstFundedBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::WalletTxFirstFundedResponseSchema**](WalletTxFirstFundedResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

