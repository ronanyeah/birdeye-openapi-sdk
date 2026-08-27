# PostWalletV2PnlDetailsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet** | **String** |  | 
**token_addresses** | Option<**Vec<String>**> |  | [optional]
**duration** | Option<**Duration**> |  (enum: all, 90d, 30d, 7d, 24h) | [optional][default to All]
**position_scope** | Option<**PositionScope**> | Calculation mode for PnL. duration_only calculates PnL only for each selected time bucket. cumulative calculates realized_pnl cumulatively from the start time, while unrealized_pnl is based on the all-time open position. Defaults to duration_only. (enum: duration_only, cumulative) | [optional][default to DurationOnly]
**pnl_method** | Option<**PnlMethod**> | PNL calculation method. `wac` (Weighted Average Cost): calculates PNL for each sell against the average cost of the position held at the time of the sell. Buys only re-average the cost of the remaining inventory, and previously realized sell PNL is not affected by later trades. `netcash` (Net Cash): calculates PNL across the full trade history using the spread between cumulative average sell price and cumulative average buy price. The buy average includes all buys and is not reduced by sells, so later buys can change the reported PNL. (enum: wac, net_cash) | [optional][default to NetCash]
**sort_type** | Option<**SortType**> |  (enum: asc, desc) | [optional][default to Desc]
**sort_by** | Option<**SortBy**> |  (enum: last_trade) | [optional][default to LastTrade]
**limit** | Option<**i32**> |  | [optional][default to 10]
**offset** | Option<**i32**> |  | [optional][default to 0]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


