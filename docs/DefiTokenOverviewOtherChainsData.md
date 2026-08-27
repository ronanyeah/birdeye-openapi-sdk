# DefiTokenOverviewOtherChainsData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | Option<**String**> | Token mint or contract address. | [optional]
**decimals** | Option<**i32**> | Number of decimal places used by the token. | [optional]
**symbol** | Option<**String**> | Ticker symbol for the token. | [optional]
**name** | Option<**String**> | Display name of the token. | [optional]
**market_cap** | Option<**f64**> | Current market capitalization based on circulating supply and latest price. | [optional]
**fdv** | Option<**f64**> | Fully diluted valuation based on total supply and latest price. | [optional]
**total_supply** | Option<**f64**> | Total token supply. On Solana Token-2022 scaled UI mode this may be scaled for display. | [optional]
**circulating_supply** | Option<**f64**> | Circulating token supply. On Solana Token-2022 scaled UI mode this may be scaled for display. | [optional]
**extensions** | Option<[**std::collections::HashMap<String, models::DefiTokenOverviewCoreChainsDataExtensionsValue>**](DefiTokenOverviewCoreChainsDataExtensionsValue.md)> | Optional token metadata links and external identifiers. | [optional]
**logo_uri_alt** | Option<**String**> | Logo image URL for the token. | [optional]
**liquidity** | Option<**f64**> | Current token liquidity in USD. | [optional]
**last_trade_unix_time** | Option<**i32**> | Unix timestamp in seconds of the latest observed trade. | [optional]
**last_trade_human_time** | Option<**String**> | Human-readable timestamp of the latest observed trade. | [optional]
**price** | Option<**f64**> | Latest token price in USD. | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | Token creation or indexing timestamp when available on that chain family. | [optional]
**last_price_updated_unix_time** | Option<**i32**> | Unix timestamp in seconds when the latest price was updated in the overview cache. | [optional]
**watch** | Option<**f64**> | Tracked watch count when available on that chain family. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


