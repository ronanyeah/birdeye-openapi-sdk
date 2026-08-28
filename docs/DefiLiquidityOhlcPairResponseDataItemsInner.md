# DefiLiquidityOhlcPairResponseDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pair_address** | **String** | Pair address this liquidity candle belongs to. | 
**base_mint** | **String** | Base token mint or contract address for the pair. | 
**quote_mint** | **String** | Quote token mint or contract address for the pair. | 
**timestamp** | **chrono::DateTime<chrono::FixedOffset>** | Human-readable timestamp for the candle open time. | 
**unix_time** | **i32** | Unix timestamp in seconds for the candle open time. | 
**open_liquidity_usd** | **f64** | Pair liquidity in USD at the start of the candle. | 
**high_liquidity_usd** | **f64** | Highest pair liquidity in USD reached during the candle. | 
**low_liquidity_usd** | **f64** | Lowest pair liquidity in USD reached during the candle. | 
**close_liquidity_usd** | **f64** | Pair liquidity in USD at the end of the candle. | 
**open_base_balance** | **f64** | Raw base-token reserve balance at the start of the candle. | 
**high_base_balance** | **f64** | Highest raw base-token reserve balance during the candle. | 
**low_base_balance** | **f64** | Lowest raw base-token reserve balance during the candle. | 
**close_base_balance** | **f64** | Raw base-token reserve balance at the end of the candle. | 
**open_quote_balance** | **f64** | Raw quote-token reserve balance at the start of the candle. | 
**high_quote_balance** | **f64** | Highest raw quote-token reserve balance during the candle. | 
**low_quote_balance** | **f64** | Lowest raw quote-token reserve balance during the candle. | 
**close_quote_balance** | **f64** | Raw quote-token reserve balance at the end of the candle. | 
**open_base_amount_ui** | Option<**f64**> | UI-formatted base-token reserve amount at the start of the candle. | [optional]
**high_base_amount_ui** | Option<**f64**> | Highest UI-formatted base-token reserve amount during the candle. | [optional]
**low_base_amount_ui** | Option<**f64**> | Lowest UI-formatted base-token reserve amount during the candle. | [optional]
**close_base_amount_ui** | Option<**f64**> | UI-formatted base-token reserve amount at the end of the candle. | [optional]
**open_quote_amount_ui** | Option<**f64**> | UI-formatted quote-token reserve amount at the start of the candle. | [optional]
**high_quote_amount_ui** | Option<**f64**> | Highest UI-formatted quote-token reserve amount during the candle. | [optional]
**low_quote_amount_ui** | Option<**f64**> | Lowest UI-formatted quote-token reserve amount during the candle. | [optional]
**close_quote_amount_ui** | Option<**f64**> | UI-formatted quote-token reserve amount at the end of the candle. | [optional]
**base_open_price** | **f64** | Base token price in USD at the start of the candle. | 
**base_high_price** | **f64** | Highest base token price in USD during the candle. | 
**base_low_price** | **f64** | Lowest base token price in USD during the candle. | 
**base_close_price** | **f64** | Base token price in USD at the end of the candle. | 
**quote_open_price** | **f64** | Quote token price in USD at the start of the candle. | 
**quote_high_price** | **f64** | Highest quote token price in USD during the candle. | 
**quote_low_price** | **f64** | Lowest quote token price in USD during the candle. | 
**quote_close_price** | **f64** | Quote token price in USD at the end of the candle. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


