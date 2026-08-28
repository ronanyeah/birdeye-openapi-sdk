# TokenWalletTagsTrackerDetailsResponseDataItemsInnerWalletsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet** | Option<**String**> | Wallet address. | [optional]
**volume_buy** | Option<**f64**> | Token amount bought by the wallet in this bucket. | [optional]
**volume_sell** | Option<**f64**> | Token amount sold by the wallet in this bucket. | [optional]
**volume_buy_usd** | Option<**f64**> | USD value of the buy volume in this bucket. | [optional]
**volume_sell_usd** | Option<**f64**> | USD value of the sell volume in this bucket. | [optional]
**tx_buy_count** | Option<**i32**> | Number of buy transactions by the wallet in this bucket. | [optional]
**tx_sell_count** | Option<**i32**> | Number of sell transactions by the wallet in this bucket. | [optional]
**tags** | Option<**Vec<Tags>**> | Wallet tags for this token. Supported tags: `dev`, `sniper`, `smart_trader`, `kol`. (enum: dev, sniper, smart_trader, kol) | [optional]
**is_top_10_holder** | Option<**bool**> | True when the wallet is one of the token's top 10 holders. Present only when top_10_holder=true. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


