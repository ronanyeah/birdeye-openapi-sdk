# IdentitySingleResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | Option<**String**> | The resolved wallet address. | [optional]
**input_domain** | Option<**String**> | Present only when a .sol domain was passed as the input; the domain that resolved to this address. | [optional]
**r#type** | Option<**Type**> | Identity class of the address. Drives how a client should render it. `unknown` means no identity is known. (enum: wallet, exchange, protocol, token, program, unknown) | [optional]
**entity** | Option<**String**> | The named owner when known (e.g. Binance, Jupiter, Astralane). Absent for anonymous wallets. | [optional]
**label** | Option<**String**> | Human-readable display name. For a wallet identified only by a .sol domain, this is its first (shortest) domain. | [optional]
**category** | Option<**String**> | Broad grouping behind the type (e.g. Wallet, Exchange, Protocol, Token). | [optional]
**tags** | Option<**Vec<String>**> | Extra descriptors attached to the identity (e.g. a KOL's name, deposit). Empty array when none apply. | [optional]
**domains** | Option<**Vec<String>**> | The .sol domains a wallet owns — a preview capped at 20, ordered shortest-first then alphabetical. Returned only for type=wallet; use the domains endpoint for the full list. | [optional]
**domains_total** | Option<**i32**> | True number of .sol domains the wallet owns (the domains array above is a capped preview). | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


