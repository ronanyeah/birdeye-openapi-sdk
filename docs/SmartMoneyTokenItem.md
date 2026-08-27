# SmartMoneyTokenItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | Option<**String**> | Token mint or contract address. | [optional]
**price** | Option<**f64**> | Latest token price in USD. | [optional]
**liquidity** | Option<**f64**> | Current token liquidity in USD. | [optional]
**market_cap** | Option<**f64**> | Current token market capitalization in USD. | [optional]
**net_flow** | Option<**f64**> | Net smart-money flow for the selected time window and cohort. | [optional]
**smart_traders_no** | Option<**i32**> | Number of smart-trader wallets contributing to the signal. | [optional]
**trader_style** | Option<**String**> | Smart-money cohort or trader-style label used for the ranking. | [optional]
**volume_usd** | Option<**f64**> | Total USD trading volume associated with the smart-money activity. | [optional]
**volume_buy_usd** | Option<**f64**> | Buy-side USD volume attributed to smart-money wallets. | [optional]
**volume_sell_usd** | Option<**f64**> | Sell-side USD volume attributed to smart-money wallets. | [optional]
**symbol** | Option<**String**> | Token symbol. | [optional]
**name** | Option<**String**> | Token display name. | [optional]
**logo_uri** | Option<**String**> | Token logo URL. | [optional]
**price_change_percent** | Option<**f64**> | Price change percentage over the requested ranking window. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


