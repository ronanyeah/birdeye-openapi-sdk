# LegacyPairTradeItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tx_hash** | Option<**String**> | Transaction signature or hash. | [optional]
**source** | Option<**String**> | DEX, AMM, or venue source. | [optional]
**block_unix_time** | Option<**i32**> | Block timestamp in Unix seconds. | [optional]
**tx_type** | Option<**String**> | Transaction classification, typically `swap`. | [optional]
**address** | Option<**String**> | Pair or market address the trade belongs to. | [optional]
**owner** | Option<**String**> | Primary wallet that initiated or owned the trade flow. | [optional]
**from** | Option<[**models::LegacyAssetMovement**](LegacyAssetMovement.md)> |  | [optional]
**to** | Option<[**models::LegacyAssetMovement**](LegacyAssetMovement.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


