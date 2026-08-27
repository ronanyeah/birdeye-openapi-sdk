# BlockchainTransactionDetailResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signatures** | Option<**Vec<String>**> | Transaction signatures attached to the Solana transaction. | [optional]
**signers** | Option<**Vec<String>**> | Accounts that signed the transaction. | [optional]
**slot** | Option<**i32**> | Solana slot containing the transaction. | [optional]
**fee** | Option<**i32**> | Total lamports paid in transaction fees. | [optional]
**priority_fee** | Option<**i32**> | Lamports paid as prioritization fee. | [optional]
**cost_units** | Option<**i32**> | Cost units charged by the Solana runtime for the transaction. | [optional]
**compute_units_consumed** | Option<**i32**> | Actual compute units consumed by the transaction. | [optional]
**sol_balance_changes** | Option<[**Vec<models::BlockchainTransactionDetailResponseDataSolBalanceChangesInner>**](BlockchainTransactionDetailResponseDataSolBalanceChangesInner.md)> | SOL balance deltas for accounts touched by the transaction. | [optional]
**token_balance_changes** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | Token balance deltas for token accounts touched by the transaction when available. | [optional]
**instructions** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | Parsed top-level instructions when available. | [optional]
**inner_instructions** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | Parsed inner instructions when available. | [optional]
**logs** | Option<**Vec<String>**> | Program log lines emitted during execution when available. | [optional]
**block_time** | Option<**i32**> | Block timestamp in Unix seconds when available. | [optional]
**status** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Execution status object returned by the Solana runtime when available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


