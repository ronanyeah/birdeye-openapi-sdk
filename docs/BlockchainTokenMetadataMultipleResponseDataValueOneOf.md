# BlockchainTokenMetadataMultipleResponseDataValueOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**supply** | Option<**i64**> | Raw total supply reported by the mint. | [optional]
**decimals** | Option<**i32**> | Number of decimals used by the mint. | [optional]
**is_initialized** | Option<**bool**> | Whether the mint account is initialized. | [optional]
**mint_authority** | Option<**String**> | Current mint authority, if minting is still allowed. | [optional]
**freeze_authority** | Option<**String**> | Current freeze authority, if freezing is supported. | [optional]
**is_nft** | Option<**bool**> | Whether the mint is classified as an NFT. | [optional]
**key** | Option<**String**> | Metaplex metadata account discriminator or key type. | [optional]
**update_authority** | Option<**String**> | Metaplex update authority that can change metadata. | [optional]
**name** | Option<**String**> | Token or NFT name from metadata. | [optional]
**symbol** | Option<**String**> | Token or NFT symbol from metadata. | [optional]
**uri** | Option<**String**> | Metadata URI published by the token creator. | [optional]
**seller_fee_basis_points** | Option<**i32**> | Royalty basis points stored in Metaplex metadata. | [optional]
**creators** | Option<[**Vec<models::BlockchainTokenMetadataResponseDataCreatorsInner>**](BlockchainTokenMetadataResponseDataCreatorsInner.md)> | Creator entries declared in the token metadata. | [optional]
**primary_sale_happened** | Option<**bool**> | Whether the primary sale flag has been set in metadata. | [optional]
**is_mutable** | Option<**bool**> | Whether the metadata can still be modified. | [optional]
**edition_nonce** | Option<**i32**> | Edition nonce when the mint is part of a Metaplex master-edition flow. | [optional]
**token_standard** | Option<**String**> | Metaplex token standard classification. | [optional]
**collection** | Option<[**models::BlockchainTokenMetadataResponseDataCollection**](BlockchainTokenMetadataResponseDataCollection.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


