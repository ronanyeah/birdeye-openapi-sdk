# IdentityDomainsResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **String** | The wallet the domains belong to. | 
**total** | **i32** | True number of .sol domains the wallet owns across all pages. | 
**offset** | **i32** | The pagination offset echoed back from the request. | 
**limit** | **i32** | The page size echoed back from the request. | 
**domains** | **Vec<String>** | The requested page of domain names, ordered shortest-first then alphabetical. Page 1 (offset=0) matches the domains preview from the single/multiple endpoints. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


