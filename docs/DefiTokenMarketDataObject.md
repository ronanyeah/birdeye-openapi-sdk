# DefiTokenMarketDataObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **String** | Token mint or contract address. | 
**price** | **f64** | Latest token price in USD. | 
**liquidity** | **f64** | Current token liquidity in USD. | 
**total_supply** | **f64** | Total token supply tracked for market-cap calculations. | 
**circulating_supply** | **f64** | Circulating token supply used for market-cap calculations. | 
**market_cap** | **f64** | Current market capitalization based on circulating supply and latest price. | 
**fdv** | **f64** | Fully diluted valuation based on total supply and latest price. | 
**holder** | Option<**f64**> | Current number of holders when holder data is available for the chain. | [optional]
**is_scaled_ui_token** | Option<**bool**> | True when the token uses Solana Token-2022 scaled UI amounts. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier for Token-2022 assets. Present when scaled UI metadata is available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


