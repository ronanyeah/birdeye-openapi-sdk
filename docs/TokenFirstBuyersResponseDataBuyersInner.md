# TokenFirstBuyersResponseDataBuyersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet_address** | Option<**String**> | Wallet address of the buyer | [optional]
**block_number** | Option<**i32**> | Block number of the wallet's first buy transaction for this token | [optional]
**block_unix_time** | Option<**i32**> | Unix timestamp (seconds) of the wallet's first buy transaction for this token | [optional]
**first_buy_volume** | Option<**f64**> | Token amount bought in the wallet's first buy transaction | [optional]
**first_buy_volume_usd** | Option<**f64**> | USD value of the first buy | [optional]
**total_buy_volume** | Option<**f64**> | Cumulative token amount the wallet has bought up to now | [optional]
**total_buy_volume_usd** | Option<**f64**> | Cumulative buy volume in USD up to now | [optional]
**initial_holding** | Option<**f64**> | Token balance right after the first buy. May include tokens transferred in beforehand. | [optional]
**current_holding** | Option<**f64**> | Token amount the wallet currently holds | [optional]
**position_status** | Option<**PositionStatus**> | Position status of the wallet relative to its initial holding (the amount it held right after its first buy): - `buy_more`: current_holding > initial_holding — the wallet actively bought more (highest conviction). - `hold`: current_holding == initial_holding — the wallet is holding, nothing sold yet. - `sell_partial`: initial_holding × 0.01 < current_holding < initial_holding — the wallet sold a meaningful portion. - `sell_all`: current_holding <= initial_holding × 0.01 — the wallet sold almost everything (≤ 1% dust left). (enum: buy_more, hold, sell_partial, sell_all) | [optional]
**tags** | Option<**Vec<Tags>**> | Wallet classification tags. Supported tags: `bundler`, `sniper`, `insider`, `dev`, `smart_trader`, `kol`. Empty when the wallet carries no tag. (enum: bundler, sniper, insider, dev, smart_trader, kol) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


