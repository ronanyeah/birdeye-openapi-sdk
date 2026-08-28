# DefiOhlcvPairV3ResponseDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**o** | **f64** | Open price at the start of the candle. | 
**h** | **f64** | Highest traded price during the candle. | 
**l** | **f64** | Lowest traded price during the candle. | 
**c** | **f64** | Close price at the end of the candle. | 
**v** | **f64** | Traded base-token volume during the candle. | 
**v_usd** | **f64** | Traded volume converted to USD for the same candle. | 
**address** | **String** | Pair address the candle belongs to. | 
**r#type** | **String** | Candle interval such as `1s`, `1m`, `1H`, or `1D`. | 
**unix_time** | **i32** | Unix timestamp in seconds for the candle open time. | 
**currency** | Option<**String**> | Quote currency used for price fields in this candle. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


