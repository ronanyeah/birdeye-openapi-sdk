# SolanaTokenSecurityData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**creator_address** | Option<**String**> | Wallet or contract address identified as the token creator or deployer. | [optional]
**creator_balance** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**creator_percentage** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**owner_address** | Option<**String**> | Current token owner or privileged owner address, when the token standard exposes one. | [optional]
**owner_balance** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**owner_percentage** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**total_supply** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**creator_owner_address** | Option<**String**> | Owner of the creator wallet when that relationship is known. | [optional]
**owner_of_owner_address** | Option<**String**> | Owner of ownerAddress when Birdeye can resolve a higher-level owner. | [optional]
**creation_tx** | Option<**String**> | Transaction signature that created the token or mint account. | [optional]
**creation_time** | Option<**i32**> | Unix timestamp in seconds when the token was created. | [optional]
**creation_slot** | Option<**i32**> | Solana slot when the token was created. | [optional]
**mint_tx** | Option<**String**> | Transaction signature for the mint or initial issuance event. | [optional]
**mint_time** | Option<**i32**> | Unix timestamp in seconds of the mint or issuance event. | [optional]
**mint_slot** | Option<**i32**> | Solana slot of the mint or issuance event. | [optional]
**metaplex_update_authority** | Option<**String**> | Metaplex update authority that can modify on-chain token metadata. | [optional]
**metaplex_owner_update_authority** | Option<**String**> | Owner of the Metaplex update authority, when resolvable. | [optional]
**metaplex_update_authority_balance** | Option<**f64**> | Current token balance held by the Metaplex update authority. | [optional]
**metaplex_update_authority_percent** | Option<**f64**> | Share of total supply held by the Metaplex update authority. Multiply by 100 if you need percent display. | [optional]
**mutable_metadata** | Option<**bool**> | Whether token metadata is still mutable. | [optional]
**top10_holder_balance** | Option<**f64**> | Combined token balance held by the top 10 holder accounts. | [optional]
**top10_holder_percent** | Option<**f64**> | Combined share of total supply held by the top 10 holder accounts. | [optional]
**top10_user_balance** | Option<**f64**> | Combined token balance held by the top 10 unique users after deduplicating related holder accounts. | [optional]
**top10_user_percent** | Option<**f64**> | Combined share of total supply held by the top 10 unique users. | [optional]
**is_true_token** | Option<**bool**> | Birdeye trust heuristic for whether the token is recognized as the intended or canonical asset. | [optional]
**fake_token** | Option<**bool**> | Birdeye heuristic flag for likely imitation or spoofed tokens. | [optional]
**pre_market_holder** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | List of pre-market or pre-launch holders when such attribution is available. | [optional]
**lock_info** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Lock metadata for the token or related pool when supported. | [optional]
**freezeable** | Option<**bool**> | Whether the token can be frozen by a privileged authority. | [optional]
**freeze_authority** | Option<**String**> | Authority address that can freeze token accounts on supported token standards. | [optional]
**transfer_fee_enable** | Option<**bool**> | Whether transfer fees are enabled for the token. | [optional]
**transfer_fee_data** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Transfer fee configuration object for supported token standards. | [optional]
**is_token2022** | Option<**bool**> | Whether this asset uses the Token-2022 program. | [optional]
**non_transferable** | Option<**bool**> | Whether the token is configured as non-transferable. | [optional]
**jup_strict_list** | Option<**bool**> | Whether the token appears on Jupiter's strict list. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


