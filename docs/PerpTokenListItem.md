# PerpTokenListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | Option<**String**> | Perpetual market symbol, such as `BTC` or `ETH`. | [optional]
**long_io** | Option<**f64**> | Total long open interest for the token market. | [optional]
**short_io** | Option<**f64**> | Total short open interest for the token market. | [optional]
**open_interest** | Option<**f64**> | Combined open interest across long and short positions. | [optional]
**margin** | Option<**f64**> | Total margin currently backing all open positions. | [optional]
**margin_used** | Option<**f64**> | Margin actively committed to current positions. | [optional]
**entry_margin** | Option<**f64**> | Margin value measured at entry prices across current positions. | [optional]
**unrealized_pnl** | Option<**f64**> | Aggregate unrealized profit and loss across all current positions. | [optional]
**leverage** | Option<**f64**> | Aggregate effective leverage across open positions. | [optional]
**bias** | Option<**f64**> | Net directional bias between long and short positioning. Positive values indicate long skew; negative values indicate short skew. | [optional]
**bias_text** | Option<**String**> | Human-readable interpretation of the positioning bias. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


