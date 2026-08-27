# TokenWalletTagsTrackerResponseDataGroupsTagsDevInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unix_time** | Option<**i32**> | Bucket open time as a unix timestamp in seconds. | [optional]
**volume_buy** | Option<**f64**> | Token amount bought by the group in this bucket. | [optional]
**volume_sell** | Option<**f64**> | Token amount sold by the group in this bucket. | [optional]
**volume_buy_usd** | Option<**f64**> | USD value of the buy volume in this bucket. | [optional]
**volume_sell_usd** | Option<**f64**> | USD value of the sell volume in this bucket. | [optional]
**wallet_buy_count** | Option<**i32**> | Number of distinct wallets in the group with a buy leg in this bucket. | [optional]
**wallet_sell_count** | Option<**i32**> | Number of distinct wallets in the group with a sell leg in this bucket. | [optional]
**tx_buy_count** | Option<**i32**> | Number of (wallet, transaction) pairs with a buy leg. A bundled transaction touching N wallets counts N times, so this is not a distinct transaction count. | [optional]
**tx_sell_count** | Option<**i32**> | Number of (wallet, transaction) pairs with a sell leg. A bundled transaction touching N wallets counts N times, so this is not a distinct transaction count. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


