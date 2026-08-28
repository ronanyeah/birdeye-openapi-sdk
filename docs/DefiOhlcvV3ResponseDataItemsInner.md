# DefiOhlcvV3ResponseDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**o** | **f64** | Open price at the start of the candle. | 
**h** | **f64** | Highest traded price during the candle. | 
**l** | **f64** | Lowest traded price during the candle. | 
**c** | **f64** | Close price at the end of the candle. | 
**v** | **f64** | Traded token volume during the candle. | 
**v_usd** | Option<**f64**> | Traded volume converted to USD for the same candle. | [optional]
**address** | **String** | Token address the candle belongs to. | 
**r#type** | **String** | Candle interval such as `1s`, `1m`, `1H`, or `1D`. | 
**unix_time** | **i32** | Unix timestamp in seconds for the candle open time. | 
**currency** | **String** | Quote currency used for price fields in this candle. | 
**scaled_o** | Option<**f64**> | Open price adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]
**scaled_h** | Option<**f64**> | High price adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]
**scaled_l** | Option<**f64**> | Low price adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]
**scaled_c** | Option<**f64**> | Close price adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]
**scaled_v** | Option<**f64**> | Volume adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


