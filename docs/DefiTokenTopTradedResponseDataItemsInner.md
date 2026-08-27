# DefiTokenTopTradedResponseDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token_address** | Option<**String**> | Token address used for the ranking request. | [optional]
**owner** | Option<**String**> | Trader wallet address. | [optional]
**tags** | Option<**Vec<serde_json::Value>**> | Solana wallet tags assigned to the trader, such as dev, bundler, sniper, insider, or smart_trader. | [optional]
**r#type** | Option<**String**> | Timeframe label for the returned ranking row, such as 24h, matching the effective analysis window. | [optional]
**volume** | Option<**f64**> | Total token volume traded by this wallet over the selected time window. | [optional]
**trade** | Option<**i32**> | Total trade count for this wallet over the selected time window. | [optional]
**trade_buy** | Option<**i32**> | Number of buy trades executed by this wallet. | [optional]
**trade_sell** | Option<**i32**> | Number of sell trades executed by this wallet. | [optional]
**volume_buy** | Option<**f64**> | Total token amount bought by this wallet. | [optional]
**volume_sell** | Option<**f64**> | Total token amount sold by this wallet. | [optional]
**volume_buy_usd** | Option<**f64**> | USD value of all buys executed by this wallet. | [optional]
**volume_sell_usd** | Option<**f64**> | USD value of all sells executed by this wallet. | [optional]
**volume_usd** | Option<**f64**> | Total USD trading volume for this wallet, typically buy-side plus sell-side USD volume. | [optional]
**total_pnl** | Option<**f64**> | Combined realized and unrealized PnL for this trader. | [optional]
**unrealized_pnl** | Option<**f64**> | Mark-to-market PnL of the trader's remaining open token position. | [optional]
**realized_pnl** | Option<**f64**> | PnL already realized from completed sell activity. | [optional]
**hold_volume** | Option<**f64**> | Current token amount still held by this trader. Most relevant for Solana hold-volume ranking. | [optional]
**hold_volume_usd** | Option<**f64**> | Current USD value of the trader's remaining held token position. | [optional]
**hold_avg_price** | Option<**f64**> | Average cost basis of the trader's remaining held token position. | [optional]
**avg_buy_price** | Option<**f64**> | Average buy price across the trader's buy history for the token. | [optional]
**avg_sell_price** | Option<**f64**> | Average sell price across the trader's sell history for the token. | [optional]
**first_trade_unix_time** | Option<**f64**> | Unix timestamp in seconds of the trader's first recorded trade for the token. | [optional]
**last_trade_unix_time** | Option<**f64**> | Unix timestamp in seconds of the trader's most recent recorded trade for the token. | [optional]
**net_worth** | Option<**f64**> | Trader wallet net worth. Returned on Solana when get_holders_networth=true. | [optional]
**sol_balance** | Option<**f64**> | Trader wallet SOL balance. Returned on Solana when get_holders_networth=true. | [optional]
**is_scaled_ui_token** | Option<**bool**> | Whether the token uses Solana Token-2022 scaled UI amount handling. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier for Solana Token-2022 tokens when applicable; otherwise null. | [optional]
**funding** | Option<[**models::DefiTokenTopTradedResponseDataItemsInnerFunding**](DefiTokenTopTradedResponseDataItemsInnerFunding.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


