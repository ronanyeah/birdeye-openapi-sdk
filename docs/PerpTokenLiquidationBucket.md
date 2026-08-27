# PerpTokenLiquidationBucket

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**low_price** | Option<**f64**> | Lower bound of the price bucket. | [optional]
**high_price** | Option<**f64**> | Upper bound of the price bucket. | [optional]
**position_count** | Option<**i32**> | Number of positions that would be affected inside this bucket. | [optional]
**long_liq_size** | Option<**f64**> | Total long position size exposed to liquidation within this bucket. | [optional]
**long_liq_value** | Option<**f64**> | USD value of long liquidations within this bucket. | [optional]
**short_liq_size** | Option<**f64**> | Total short position size exposed to liquidation within this bucket. | [optional]
**short_liq_value** | Option<**f64**> | USD value of short liquidations within this bucket. | [optional]
**cum_long_liq_size** | Option<**f64**> | Cumulative long liquidation size from the current price toward this bucket. | [optional]
**cum_long_liq_value** | Option<**f64**> | Cumulative USD value of long liquidations from the current price toward this bucket. | [optional]
**cum_short_liq_size** | Option<**f64**> | Cumulative short liquidation size from the current price toward this bucket. | [optional]
**cum_short_liq_value** | Option<**f64**> | Cumulative USD value of short liquidations from the current price toward this bucket. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


