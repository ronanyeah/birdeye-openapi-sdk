# EvmTokenSecurityData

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
**anti_whale_modifiable** | Option<**String**> | Flag indicating whether anti-whale restrictions can still be modified. | [optional]
**buy_tax** | Option<**String**> | Configured buy tax, usually expressed as a stringified numeric value. | [optional]
**can_take_back_ownership** | Option<**String**> | Flag indicating whether ownership can be reclaimed after renouncing or transferring it. | [optional]
**cannot_buy** | Option<**String**> | Flag indicating whether buys are blocked under current contract rules. | [optional]
**cannot_sell_all** | Option<**String**> | Flag indicating whether users may be prevented from fully selling their holdings. | [optional]
**external_call** | Option<**String**> | Flag for whether the contract performs external calls that may affect trading behavior or risk. | [optional]
**hidden_owner** | Option<**String**> | Flag for whether hidden ownership or hidden privileged control is detected. | [optional]
**holder_count** | Option<**String**> | Number of holder addresses tracked for the token. | [optional]
**honeypot_with_same_creator** | Option<**String**> | Count of honeypot tokens previously linked to the same creator, when available. | [optional]
**is_anti_whale** | Option<**String**> | Flag indicating anti-whale limits such as max wallet or max transaction rules. | [optional]
**is_blacklisted** | Option<**String**> | Flag indicating blacklist logic exists or is currently active. | [optional]
**is_honeypot** | Option<**String**> | Flag indicating honeypot behavior was detected. | [optional]
**is_in_dex** | Option<**String**> | Flag indicating whether the token is currently trading on a decentralized exchange. | [optional]
**is_mintable** | Option<**String**> | Flag indicating the token supply can still be minted. | [optional]
**is_open_source** | Option<**String**> | Flag indicating verified or open-source contract code is available. | [optional]
**is_proxy** | Option<**String**> | Flag indicating the token contract uses a proxy pattern. | [optional]
**is_whitelisted** | Option<**String**> | Flag indicating whitelist logic exists or can control who is allowed to trade. | [optional]
**lp_holder_count** | Option<**String**> | Number of tracked LP holder addresses for the token's main liquidity pools. | [optional]
**lp_holders** | Option<[**Vec<models::EvmTokenSecurityDataLpHoldersInner>**](EvmTokenSecurityDataLpHoldersInner.md)> | Liquidity-provider holders and locker contracts associated with the token's LP supply. | [optional]
**lp_total_supply** | Option<**String**> | Total LP token supply tracked for the token's primary liquidity pools. | [optional]
**owner_change_balance** | Option<**String**> | Owner balance delta or owner-controlled balance metric from the security provider. | [optional]
**personal_slippage_modifiable** | Option<**String**> | Flag indicating per-wallet slippage rules can still be changed. | [optional]
**sell_tax** | Option<**String**> | Configured sell tax, usually expressed as a stringified numeric value. | [optional]
**slippage_modifiable** | Option<**String**> | Flag indicating trading slippage constraints can still be modified. | [optional]
**token_name** | Option<**String**> | Token name reported by the security provider. | [optional]
**token_symbol** | Option<**String**> | Token symbol reported by the security provider. | [optional]
**trading_cooldown** | Option<**String**> | Flag indicating whether cooldown rules exist between trades. | [optional]
**transfer_pausable** | Option<**String**> | Flag indicating token transfers can be paused by a privileged role. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


