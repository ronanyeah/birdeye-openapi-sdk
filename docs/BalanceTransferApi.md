# \BalanceTransferApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_v1_wallet_token_balance**](BalanceTransferApi.md#get_v1_wallet_token_balance) | **GET** /v1/wallet/token_balance | Wallet - Token Balance (Beta)
[**get_wallet_v2_balance_change**](BalanceTransferApi.md#get_wallet_v2_balance_change) | **GET** /wallet/v2/balance-change | Wallet - Balance Change
[**post_token_v1_transfer**](BalanceTransferApi.md#post_token_v1_transfer) | **POST** /token/v1/transfer | Token - Transfer List
[**post_token_v1_transfer_total**](BalanceTransferApi.md#post_token_v1_transfer_total) | **POST** /token/v1/transfer/total | Token - Transfer Total
[**post_wallet_v2_token_balance**](BalanceTransferApi.md#post_wallet_v2_token_balance) | **POST** /wallet/v2/token-balance | Wallet - Tokens Balance
[**post_wallet_v2_transfer**](BalanceTransferApi.md#post_wallet_v2_transfer) | **POST** /wallet/v2/transfer | Wallet - Transfer
[**post_wallet_v2_transfer_total**](BalanceTransferApi.md#post_wallet_v2_transfer_total) | **POST** /wallet/v2/transfer/total | Wallet - Transfer total



## get_v1_wallet_token_balance

> models::WalletTokenSingleResponseSchema get_v1_wallet_token_balance(x_chain, wallet, token_address, ui_amount_mode)
Wallet - Token Balance (Beta)

Retrieve the balance of a token in a wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | **String** | A chain name listed in supported networks. | [required] |[default to solana]
**wallet** | **String** | The address of a wallet. | [required] |
**token_address** | **String** | Token mint address. | [required] |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::WalletTokenSingleResponseSchema**](WalletTokenSingleResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_wallet_v2_balance_change

> models::WalletBalanceChangeResponseSchema get_wallet_v2_balance_change(address, x_chain, token_address, time_from, time_to, r#type, change_type, offset, limit, ui_amount_mode)
Wallet - Balance Change

Retrieve the balance change history of a wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the account. | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**token_address** | Option<**String**> | The address of the token contract. |  |
**time_from** | Option<**i32**> | Specify the start time using unix timestamps in seconds |  |
**time_to** | Option<**i32**> | Specify the end time using unix timestamps in seconds |  |
**r#type** | Option<**String**> |  |  |
**change_type** | Option<**String**> |  |  |
**offset** | Option<**i32**> | Make sure offset <= 10000 |  |[default to 0]
**limit** | Option<**i32**> |  |  |[default to 20]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::WalletBalanceChangeResponseSchema**](WalletBalanceChangeResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_token_v1_transfer

> models::TransferListResponseSchema post_token_v1_transfer(token_transfer_body, x_chain)
Token - Transfer List

Retrieve the transfer history of a specified token

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_transfer_body** | [**TokenTransferBody**](TokenTransferBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::TransferListResponseSchema**](TransferListResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_token_v1_transfer_total

> models::TotalTransferResponseSchema post_token_v1_transfer_total(total_token_transfer_body, x_chain)
Token - Transfer Total

Retrieve the total number of transfers for a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**total_token_transfer_body** | [**TotalTokenTransferBody**](TotalTokenTransferBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::TotalTransferResponseSchema**](TotalTransferResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_wallet_v2_token_balance

> models::WalletTokenBalanceListResponseSchema post_wallet_v2_token_balance(wallet_token_balance_body, x_chain)
Wallet - Tokens Balance

Retrieve the balances of a list of tokens in a wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet_token_balance_body** | [**WalletTokenBalanceBody**](WalletTokenBalanceBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::WalletTokenBalanceListResponseSchema**](WalletTokenBalanceListResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_wallet_v2_transfer

> models::TransferListResponseSchema post_wallet_v2_transfer(wallet_transfer_body, x_chain)
Wallet - Transfer

Retrieve list transfer of the wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**wallet_transfer_body** | [**WalletTransferBody**](WalletTransferBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::TransferListResponseSchema**](TransferListResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_wallet_v2_transfer_total

> models::TotalTransferResponseSchema post_wallet_v2_transfer_total(total_wallet_transfer_body, x_chain)
Wallet - Transfer total

Retrieve total transfer of the wallet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**total_wallet_transfer_body** | [**TotalWalletTransferBody**](TotalWalletTransferBody.md) |  | [required] |
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]

### Return type

[**models::TotalTransferResponseSchema**](TotalTransferResponseSchema.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

