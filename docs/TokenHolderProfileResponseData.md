# TokenHolderProfileResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | Option<[**models::TokenHolderProfileResponseDataToken**](TokenHolderProfileResponseDataToken.md)> |  | [optional]
**holder_summary** | Option<[**models::TokenHolderProfileResponseDataHolderSummary**](TokenHolderProfileResponseDataHolderSummary.md)> |  | [optional]
**tags** | Option<[**Vec<models::TokenHolderProfileResponseDataTagsInner>**](TokenHolderProfileResponseDataTagsInner.md)> | Breakdown by holder tag, one entry per tag. Supported tags: `bundler`, `sniper`, `insider`, `dev`, `smart_trader`, `kol`. A tag with no matching holder is still returned, with zeroed metrics. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


