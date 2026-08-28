# DefiLiquidityOhlcTokenResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Vec<models::DefiLiquidityOhlcTokenResponseDataItemsInner>**](DefiLiquidityOhlcTokenResponseDataItemsInner.md) | Liquidity candles ordered by timestamp. | 
**direction** | **Direction** | Internal cursor direction returned for the current result window. (enum: next, prev) | 
**limit** | **i32** | Number of candles requested from the upstream liquidity data service. | 
**next_cursor** | **i32** | Unix timestamp cursor for the next page of newer candles. | 
**prev_cursor** | **i32** | Unix timestamp cursor for the previous page of older candles. | 
**has_more** | **bool** | Whether another page is available in the returned direction. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


