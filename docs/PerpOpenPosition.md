# PerpOpenPosition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet** | Option<**String**> | Wallet address that owns the position. | [optional]
**wallet_first_trade** | Option<**i32**> | Unix timestamp in seconds of the wallet's first recorded perp trade. | [optional]
**token** | Option<**String**> | Perpetual market symbol for the position. | [optional]
**leverage_type** | Option<**String**> | Margin mode used by the position, such as `isolated` or `cross`. | [optional]
**leverage_value** | Option<**f64**> | Configured leverage multiplier on the position. | [optional]
**max_leverage** | Option<**f64**> | Maximum leverage allowed for this market at the time of the snapshot. | [optional]
**entry_price** | Option<**f64**> | Average entry price of the open position. | [optional]
**mark_price** | Option<**f64**> | Current mark price used for PnL and liquidation calculations. | [optional]
**liquidation_price** | Option<**f64**> | Estimated liquidation price of the position when available. | [optional]
**margin_used** | Option<**f64**> | Margin currently assigned to the position. | [optional]
**position_value** | Option<**f64**> | Current notional value of the open position. | [optional]
**roe** | Option<**f64**> | Return on equity for the position when the endpoint provides it. | [optional]
**size** | Option<**f64**> | Signed position size. Positive values indicate net long exposure; negative values indicate net short exposure. | [optional]
**unrealized_pnl** | Option<**f64**> | Current unrealized profit and loss for the position. | [optional]
**cum_funding_since_open** | Option<**f64**> | Cumulative funding paid or received since the position was opened. | [optional]
**cum_funding_since_change** | Option<**f64**> | Cumulative funding paid or received since the last position size change. | [optional]
**open_time** | Option<**i32**> | Unix timestamp in seconds when the current position was opened. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


