# PerpWalletListResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**perp_equity** | Option<**f64**> | Current total perp equity for the wallet. | [optional]
**long_value** | Option<**f64**> | Total notional value of open long positions. | [optional]
**short_value** | Option<**f64**> | Total notional value of open short positions. | [optional]
**unrealized_pnl** | Option<**f64**> | Current unrealized profit and loss across open positions. | [optional]
**order_count** | Option<**i32**> | Lifetime number of perp orders or fills tracked for the wallet. | [optional]
**order_count_90d** | Option<**i32**> | Perp orders or fills recorded during the last 90 days. | [optional]
**win** | Option<**i32**> | Lifetime number of profitable realized trades or position outcomes. | [optional]
**win_90d** | Option<**i32**> | Profitable realized trades or position outcomes during the last 90 days. | [optional]
**loss** | Option<**i32**> | Lifetime number of losing realized trades or position outcomes. | [optional]
**loss_90d** | Option<**i32**> | Losing realized trades or position outcomes during the last 90 days. | [optional]
**volume_usd** | Option<**f64**> | Lifetime perp trading volume in USD. | [optional]
**volume_90d_usd** | Option<**f64**> | Perp trading volume in USD during the last 90 days. | [optional]
**open_volume_usd** | Option<**f64**> | Lifetime USD notional value of currently open positions. | [optional]
**open_volume_90d_usd** | Option<**f64**> | USD notional value of positions opened during the last 90 days. | [optional]
**realized_pnl** | Option<**f64**> | Lifetime realized profit and loss in USD. | [optional]
**realized_pnl_90d** | Option<**f64**> | Realized profit and loss in USD during the last 90 days. | [optional]
**funding_fee** | Option<**f64**> | Lifetime net funding paid or received. | [optional]
**funding_fee_90d** | Option<**f64**> | Net funding paid or received during the last 90 days. | [optional]
**first_trade** | Option<**i32**> | Unix timestamp in seconds of the wallet's first recorded perp trade. | [optional]
**last_trade** | Option<**i32**> | Unix timestamp in seconds of the wallet's most recent recorded perp trade. | [optional]
**open_value** | Option<**f64**> | Current total notional value of all open positions. | [optional]
**total_pnl** | Option<**f64**> | Lifetime total PnL including realized and unrealized components. | [optional]
**total_pnl_90d** | Option<**f64**> | Total PnL during the last 90 days. | [optional]
**win_rate** | Option<**f64**> | Lifetime win rate across realized outcomes. | [optional]
**win_rate_90d** | Option<**f64**> | Win rate during the last 90 days. | [optional]
**roe** | Option<**f64**> | Aggregate return on equity for the wallet's perp activity. | [optional]
**roi** | Option<**f64**> | Aggregate return on invested capital across the wallet's perp activity. | [optional]
**roi_90d** | Option<**f64**> | Return on invested capital during the last 90 days. | [optional]
**bias** | Option<**f64**> | Net directional bias between long and short positioning. Positive values indicate long skew; negative values indicate short skew. | [optional]
**bias_text** | Option<**String**> | Human-readable interpretation of the positioning bias. | [optional]
**leverage** | Option<**f64**> | Aggregate effective leverage across open positions. | [optional]
**wallet** | Option<**String**> | Wallet address ranked in the list. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


