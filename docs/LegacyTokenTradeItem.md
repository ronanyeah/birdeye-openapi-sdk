# LegacyTokenTradeItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quote** | Option<[**models::LegacyAssetMovement**](LegacyAssetMovement.md)> |  | [optional]
**base** | Option<[**models::LegacyAssetMovement**](LegacyAssetMovement.md)> |  | [optional]
**from** | Option<[**models::LegacyAssetMovement**](LegacyAssetMovement.md)> |  | [optional]
**to** | Option<[**models::LegacyAssetMovement**](LegacyAssetMovement.md)> |  | [optional]
**base_price** | Option<**f64**> | Indexed USD price of the base token at the transaction time. | [optional]
**quote_price** | Option<**f64**> | Indexed USD price of the quote token at the transaction time. | [optional]
**tx_hash** | Option<**String**> | Transaction signature or hash. | [optional]
**source** | Option<**String**> | DEX, AMM, or protocol source of the trade. | [optional]
**block_unix_time** | Option<**i32**> | Block timestamp in Unix seconds. | [optional]
**tx_type** | Option<**String**> | Transaction classification, typically `swap`. | [optional]
**owner** | Option<**String**> | Primary wallet that initiated or owned the trade flow. | [optional]
**side** | Option<**String**> | Trade side relative to the requested token, such as `buy` or `sell`. | [optional]
**alias** | Option<**String**> | Optional label for the owner wallet when available. | [optional]
**price_pair** | Option<**f64**> | Executed pair price derived from the traded base and quote amounts. | [optional]
**token_price** | Option<**f64**> | Indexed USD price of the requested token at the transaction time. | [optional]
**pool_id** | Option<**String**> | Pool or market address associated with the trade. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


