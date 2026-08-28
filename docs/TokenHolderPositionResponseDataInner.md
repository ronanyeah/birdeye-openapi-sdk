# TokenHolderPositionResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet_address** | Option<**String**> | Holder wallet address | [optional]
**hold_amount** | Option<**String**> | Token amount currently held by this wallet | [optional]
**percent_of_supply** | Option<**f64**> | Percentage of total supply held by this wallet | [optional]
**buy_volume** | Option<**String**> | Total token buy volume of this wallet | [optional]
**sell_volume** | Option<**String**> | Total token sell volume of this wallet | [optional]
**buy_volume_usd** | Option<**String**> | Total buy volume in USD of this wallet | [optional]
**sell_volume_usd** | Option<**String**> | Total sell volume in USD of this wallet | [optional]
**avg_buy_price** | Option<**String**> | Average buy price in USD of this wallet | [optional]
**pnl** | Option<**String**> | Total PnL in USD for this wallet, realized and unrealized combined | [optional]
**buy_count** | Option<**i32**> | Number of buy transactions made by this wallet | [optional]
**sell_count** | Option<**i32**> | Number of sell transactions made by this wallet | [optional]
**first_trade_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | Timestamp of this wallet's first trade on the token (ISO 8601, UTC) | [optional]
**labels** | Option<**Vec<Labels>**> | Labels associated with this wallet for the given token. Supported labels: `bundler`, `sniper`, `insider`, `dev`, `smart_trader`, `kol`. (enum: bundler, sniper, insider, dev, smart_trader, kol) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


