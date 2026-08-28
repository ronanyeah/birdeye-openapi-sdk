# DefiLiquidityOhlcTokenResponseDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **String** | Token address this liquidity candle belongs to. | 
**timestamp** | **chrono::DateTime<chrono::FixedOffset>** | Human-readable timestamp for the candle open time. | 
**unix_time** | **i32** | Unix timestamp in seconds for the candle open time. | 
**open_liquidity_usd** | **f64** | Token liquidity in USD at the start of the candle. | 
**high_liquidity_usd** | **f64** | Highest token liquidity in USD reached during the candle. | 
**low_liquidity_usd** | **f64** | Lowest token liquidity in USD reached during the candle. | 
**close_liquidity_usd** | **f64** | Token liquidity in USD at the end of the candle. | 
**open_exit_liquidity_usd** | **f64** | Exit liquidity in USD at the start of the candle. | 
**high_exit_liquidity_usd** | **f64** | Highest exit liquidity in USD reached during the candle. | 
**low_exit_liquidity_usd** | **f64** | Lowest exit liquidity in USD reached during the candle. | 
**close_exit_liquidity_usd** | **f64** | Exit liquidity in USD at the end of the candle. | 
**open_stable_liquidity_usd** | **f64** | Liquidity in USD at the start of the candle across pools paired with top coins, counting both sides of each pool. | 
**high_stable_liquidity_usd** | **f64** | Highest liquidity in USD during the candle across pools paired with top coins, counting both sides of each pool. | 
**low_stable_liquidity_usd** | **f64** | Lowest liquidity in USD during the candle across pools paired with top coins, counting both sides of each pool. | 
**close_stable_liquidity_usd** | **f64** | Liquidity in USD at the end of the candle across pools paired with top coins, counting both sides of each pool. | 
**total_pairs** | **i32** | Number of token pairs contributing to the liquidity snapshot. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


