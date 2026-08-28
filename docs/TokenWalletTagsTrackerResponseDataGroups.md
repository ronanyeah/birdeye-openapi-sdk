# TokenWalletTagsTrackerResponseDataGroups

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | Option<[**models::TokenWalletTagsTrackerResponseDataGroupsTags**](TokenWalletTagsTrackerResponseDataGroupsTags.md)> |  | [optional]
**tag_combinations** | Option<[**std::collections::HashMap<String, Vec<models::TokenWalletTagsTrackerResponseDataGroupsTagsDevInner>>**](Vec.md)> | One series per exact tag set, keyed by the tags joined with an underscore in the order dev, sniper, smart_trader, kol (for example `dev`, `dev_sniper`, `dev_sniper_smart_trader_kol`). DISJOINT: every wallet falls into exactly one key, so summing across keys yields the token total. Returned only when include_tag_combinations=true. | [optional]
**top_10_holder** | Option<[**Vec<models::TokenWalletTagsTrackerResponseDataGroupsTagsDevInner>**](TokenWalletTagsTrackerResponseDataGroupsTagsDevInner.md)> | Single series for the token's top 10 holders. An independent dimension that overlaps with the tag blocks. Returned only when top_10_holder=true. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


