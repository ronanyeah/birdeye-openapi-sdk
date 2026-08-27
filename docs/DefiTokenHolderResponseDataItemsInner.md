# DefiTokenHolderResponseDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | Option<[**models::DefiTokenHolderResponseDataItemsInnerAmount**](DefiTokenHolderResponseDataItemsInnerAmount.md)> |  | [optional]
**amount_usd** | Option<**f64**> | Wallet holding amount in USD. Returned in wallet mode. | [optional]
**decimals** | Option<**i32**> | Number of decimal places used by the token mint. | [optional]
**mint** | Option<**String**> | Token mint address. | [optional]
**owner** | Option<**String**> | Wallet address that owns the token account. | [optional]
**token_account** | Option<**String**> | Token account address that holds the balance. | [optional]
**ui_amount** | Option<**f64**> | Token balance after applying decimals or Solana Token-2022 scaled UI amount when requested and supported. | [optional]
**is_scaled_ui_token** | Option<**bool**> | Whether the token uses Solana Token-2022 scaled UI amount. Returned in token_account and wallet modes. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier when the token uses scaled UI amount; otherwise null. | [optional]
**hold_avg_price** | Option<**f64**> | Average price of the current holder position. Returned in wallet mode. | [optional]
**avg_buy_price** | Option<**f64**> | Average buy price for the holder wallet. Returned in wallet mode. | [optional]
**avg_sell_price** | Option<**f64**> | Average sell price for the holder wallet. Returned in wallet mode. | [optional]
**first_trade_unix_time** | Option<**i32**> | Unix timestamp of the holder wallet's first trade for the token. Returned in wallet mode. | [optional]
**last_trade_unix_time** | Option<**i32**> | Unix timestamp of the holder wallet's last trade for the token. Returned in wallet mode. | [optional]
**net_worth** | Option<**f64**> | Holder wallet net worth. Returned only when mode=wallet and get_holder_infos=true. | [optional]
**sol_balance** | Option<**f64**> | Holder wallet SOL balance. Returned only when mode=wallet and get_holder_infos=true. | [optional]
**funding** | Option<[**models::DefiTokenHolderResponseDataItemsInnerFunding**](DefiTokenHolderResponseDataItemsInnerFunding.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


