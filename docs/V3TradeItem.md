# V3TradeItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base** | Option<[**models::V3AssetMovement**](V3AssetMovement.md)> |  | [optional]
**quote** | Option<[**models::V3AssetMovement**](V3AssetMovement.md)> |  | [optional]
**from** | Option<[**models::V3AssetMovement**](V3AssetMovement.md)> |  | [optional]
**to** | Option<[**models::V3AssetMovement**](V3AssetMovement.md)> |  | [optional]
**tx_type** | Option<**String**> | Trade classification such as `buy`, `sell`, or `swap`. | [optional]
**tx_hash** | Option<**String**> | Transaction signature or hash. | [optional]
**ins_index** | Option<**i32**> | Instruction index within the transaction. | [optional]
**inner_ins_index** | Option<**i32**> | Inner instruction index when the trade happened inside a nested call. | [optional]
**block_unix_time** | Option<**i32**> | Block timestamp in Unix seconds. | [optional]
**block_number** | Option<**i32**> | Block or slot number for the transaction. | [optional]
**volume_usd** | Option<**f64**> | Trade value in USD. | [optional]
**volume** | Option<**f64**> | Trade size in token units for the requested context. | [optional]
**owner** | Option<**String**> | Primary wallet that initiated or owned the trade flow. | [optional]
**signers** | Option<**Vec<String>**> | Signer accounts attached to the transaction when available, primarily on Solana. | [optional]
**source** | Option<**String**> | DEX, AMM, or protocol source. | [optional]
**side** | Option<**String**> | Trade side relative to the requested token when available. | [optional]
**alias** | Option<**String**> | Optional human-readable label for the owner wallet. | [optional]
**price_pair** | Option<**f64**> | Executed pair price derived from the traded amounts. | [optional]
**base_price** | Option<**f64**> | Indexed USD price of the base token at the transaction time. | [optional]
**quote_price** | Option<**f64**> | Indexed USD price of the quote token at the transaction time. | [optional]
**pool_id** | Option<**String**> | Pool or market address associated with the trade. | [optional]
**address** | Option<**String**> | Pool, pair, or contract address associated with the transaction context. | [optional]
**interacted_program_id** | Option<**String**> | Program or contract address directly interacted with by the transaction. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


