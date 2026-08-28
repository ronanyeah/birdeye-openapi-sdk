# DefiTokenTradeDataObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **String** | Token mint or contract address. | 
**liquidity** | Option<**f64**> | Current token liquidity in USD. | [optional]
**last_trade_unix_time** | **f64** | Unix timestamp in seconds of the latest observed trade. | 
**last_trade_human_time** | **String** | Human-readable timestamp of the latest observed trade. | 
**price** | **f64** | Latest token price in USD. | 
**holder** | Option<**f64**> | Current holder count when available for the chain. | [optional]
**market** | Option<**f64**> | Number of markets or pools contributing to the token's trade activity when available. | [optional]
**is_scaled_ui_token** | Option<**bool**> | True when the token uses Solana Token-2022 scaled UI amounts. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier for Token-2022 assets. Present when scaled UI metadata is available. | [optional]
**history_1m_price** | Option<**f64**> | Reference price from 1m ago used as the baseline for current price change. | [optional]
**price_change_1m_percent** | Option<**f64**> | Percentage change between the latest price and the baseline price from 1m ago. | [optional]
**history_5m_price** | Option<**f64**> | Reference price from 5m ago used as the baseline for current price change. | [optional]
**price_change_5m_percent** | Option<**f64**> | Percentage change between the latest price and the baseline price from 5m ago. | [optional]
**history_30m_price** | **f64** | Reference price from 30m ago used as the baseline for current price change. | 
**price_change_30m_percent** | **f64** | Percentage change between the latest price and the baseline price from 30m ago. | 
**history_1h_price** | **f64** | Reference price from 1h ago used as the baseline for current price change. | 
**price_change_1h_percent** | **f64** | Percentage change between the latest price and the baseline price from 1h ago. | 
**history_2h_price** | **f64** | Reference price from 2h ago used as the baseline for current price change. | 
**price_change_2h_percent** | **f64** | Percentage change between the latest price and the baseline price from 2h ago. | 
**history_4h_price** | **f64** | Reference price from 4h ago used as the baseline for current price change. | 
**price_change_4h_percent** | **f64** | Percentage change between the latest price and the baseline price from 4h ago. | 
**history_6h_price** | **f64** | Reference price from 6h ago used as the baseline for current price change. | 
**price_change_6h_percent** | **f64** | Percentage change between the latest price and the baseline price from 6h ago. | 
**history_8h_price** | **f64** | Reference price from 8h ago used as the baseline for current price change. | 
**price_change_8h_percent** | **f64** | Percentage change between the latest price and the baseline price from 8h ago. | 
**history_12h_price** | **f64** | Reference price from 12h ago used as the baseline for current price change. | 
**price_change_12h_percent** | **f64** | Percentage change between the latest price and the baseline price from 12h ago. | 
**history_24h_price** | **f64** | Reference price from 24h ago used as the baseline for current price change. | 
**price_change_24h_percent** | **f64** | Percentage change between the latest price and the baseline price from 24h ago. | 
**unique_wallet_30m** | **f64** | Number of distinct wallets that traded the token during the latest 30m window. | 
**unique_wallet_history_30m** | **f64** | Number of distinct wallets that traded the token during the previous 30m window used for comparison. | 
**unique_wallet_30m_change_percent** | **f64** | Percentage change in distinct trading wallets versus the previous 30m window. | 
**trade_30m** | **f64** | Total trade count during the latest 30m window. | 
**trade_history_30m** | **f64** | Total trade count during the previous 30m window used for comparison. | 
**trade_30m_change_percent** | **f64** | Percentage change in total trade count versus the previous 30m window. | 
**sell_30m** | **f64** | Sell-side trade count during the latest 30m window. | 
**sell_history_30m** | **f64** | Sell-side trade count during the previous 30m window used for comparison. | 
**sell_30m_change_percent** | **f64** | Percentage change in sell-side trade count versus the previous 30m window. | 
**buy_30m** | **f64** | Buy-side trade count during the latest 30m window. | 
**buy_history_30m** | **f64** | Buy-side trade count during the previous 30m window used for comparison. | 
**buy_30m_change_percent** | **f64** | Percentage change in buy-side trade count versus the previous 30m window. | 
**volume_30m** | **f64** | Total traded token volume during the latest 30m window. | 
**volume_30m_usd** | **f64** | Total traded USD volume during the latest 30m window. | 
**volume_history_30m** | **f64** | Total traded token volume during the previous 30m window used for comparison. | 
**volume_history_30m_usd** | **f64** | Total traded USD volume during the previous 30m window used for comparison. | 
**volume_30m_change_percent** | **f64** | Percentage change in total traded token volume versus the previous 30m window. | 
**volume_buy_30m** | **f64** | Buy-side token volume during the latest 30m window. | 
**volume_buy_30m_usd** | **f64** | Buy-side USD volume during the latest 30m window. | 
**volume_buy_history_30m** | **f64** | Buy-side token volume during the previous 30m window used for comparison. | 
**volume_buy_history_30m_usd** | **f64** | Buy-side USD volume during the previous 30m window used for comparison. | 
**volume_buy_30m_change_percent** | **f64** | Percentage change in buy-side token volume versus the previous 30m window. | 
**volume_sell_30m** | **f64** | Sell-side token volume during the latest 30m window. | 
**volume_sell_30m_usd** | **f64** | Sell-side USD volume during the latest 30m window. | 
**volume_sell_history_30m** | **f64** | Sell-side token volume during the previous 30m window used for comparison. | 
**volume_sell_history_30m_usd** | **f64** | Sell-side USD volume during the previous 30m window used for comparison. | 
**volume_sell_30m_change_percent** | **f64** | Percentage change in sell-side token volume versus the previous 30m window. | 
**unique_wallet_1h** | **f64** | Number of distinct wallets that traded the token during the latest 1h window. | 
**unique_wallet_history_1h** | **f64** | Number of distinct wallets that traded the token during the previous 1h window used for comparison. | 
**unique_wallet_1h_change_percent** | **f64** | Percentage change in distinct trading wallets versus the previous 1h window. | 
**trade_1h** | **f64** | Total trade count during the latest 1h window. | 
**trade_history_1h** | **f64** | Total trade count during the previous 1h window used for comparison. | 
**trade_1h_change_percent** | **f64** | Percentage change in total trade count versus the previous 1h window. | 
**sell_1h** | **f64** | Sell-side trade count during the latest 1h window. | 
**sell_history_1h** | **f64** | Sell-side trade count during the previous 1h window used for comparison. | 
**sell_1h_change_percent** | **f64** | Percentage change in sell-side trade count versus the previous 1h window. | 
**buy_1h** | **f64** | Buy-side trade count during the latest 1h window. | 
**buy_history_1h** | **f64** | Buy-side trade count during the previous 1h window used for comparison. | 
**buy_1h_change_percent** | **f64** | Percentage change in buy-side trade count versus the previous 1h window. | 
**volume_1h** | **f64** | Total traded token volume during the latest 1h window. | 
**volume_1h_usd** | **f64** | Total traded USD volume during the latest 1h window. | 
**volume_history_1h** | **f64** | Total traded token volume during the previous 1h window used for comparison. | 
**volume_history_1h_usd** | **f64** | Total traded USD volume during the previous 1h window used for comparison. | 
**volume_1h_change_percent** | **f64** | Percentage change in total traded token volume versus the previous 1h window. | 
**volume_buy_1h** | **f64** | Buy-side token volume during the latest 1h window. | 
**volume_buy_1h_usd** | **f64** | Buy-side USD volume during the latest 1h window. | 
**volume_buy_history_1h** | **f64** | Buy-side token volume during the previous 1h window used for comparison. | 
**volume_buy_history_1h_usd** | **f64** | Buy-side USD volume during the previous 1h window used for comparison. | 
**volume_buy_1h_change_percent** | **f64** | Percentage change in buy-side token volume versus the previous 1h window. | 
**volume_sell_1h** | **f64** | Sell-side token volume during the latest 1h window. | 
**volume_sell_1h_usd** | **f64** | Sell-side USD volume during the latest 1h window. | 
**volume_sell_history_1h** | **f64** | Sell-side token volume during the previous 1h window used for comparison. | 
**volume_sell_history_1h_usd** | **f64** | Sell-side USD volume during the previous 1h window used for comparison. | 
**volume_sell_1h_change_percent** | **f64** | Percentage change in sell-side token volume versus the previous 1h window. | 
**unique_wallet_2h** | **f64** | Number of distinct wallets that traded the token during the latest 2h window. | 
**unique_wallet_history_2h** | **f64** | Number of distinct wallets that traded the token during the previous 2h window used for comparison. | 
**unique_wallet_2h_change_percent** | **f64** | Percentage change in distinct trading wallets versus the previous 2h window. | 
**trade_2h** | **f64** | Total trade count during the latest 2h window. | 
**trade_history_2h** | **f64** | Total trade count during the previous 2h window used for comparison. | 
**trade_2h_change_percent** | **f64** | Percentage change in total trade count versus the previous 2h window. | 
**sell_2h** | **f64** | Sell-side trade count during the latest 2h window. | 
**sell_history_2h** | **f64** | Sell-side trade count during the previous 2h window used for comparison. | 
**sell_2h_change_percent** | **f64** | Percentage change in sell-side trade count versus the previous 2h window. | 
**buy_2h** | **f64** | Buy-side trade count during the latest 2h window. | 
**buy_history_2h** | **f64** | Buy-side trade count during the previous 2h window used for comparison. | 
**buy_2h_change_percent** | **f64** | Percentage change in buy-side trade count versus the previous 2h window. | 
**volume_2h** | **f64** | Total traded token volume during the latest 2h window. | 
**volume_2h_usd** | **f64** | Total traded USD volume during the latest 2h window. | 
**volume_history_2h** | **f64** | Total traded token volume during the previous 2h window used for comparison. | 
**volume_history_2h_usd** | **f64** | Total traded USD volume during the previous 2h window used for comparison. | 
**volume_2h_change_percent** | **f64** | Percentage change in total traded token volume versus the previous 2h window. | 
**volume_buy_2h** | **f64** | Buy-side token volume during the latest 2h window. | 
**volume_buy_2h_usd** | **f64** | Buy-side USD volume during the latest 2h window. | 
**volume_buy_history_2h** | **f64** | Buy-side token volume during the previous 2h window used for comparison. | 
**volume_buy_history_2h_usd** | **f64** | Buy-side USD volume during the previous 2h window used for comparison. | 
**volume_buy_2h_change_percent** | **f64** | Percentage change in buy-side token volume versus the previous 2h window. | 
**volume_sell_2h** | **f64** | Sell-side token volume during the latest 2h window. | 
**volume_sell_2h_usd** | **f64** | Sell-side USD volume during the latest 2h window. | 
**volume_sell_history_2h** | **f64** | Sell-side token volume during the previous 2h window used for comparison. | 
**volume_sell_history_2h_usd** | **f64** | Sell-side USD volume during the previous 2h window used for comparison. | 
**volume_sell_2h_change_percent** | **f64** | Percentage change in sell-side token volume versus the previous 2h window. | 
**unique_wallet_4h** | **f64** | Number of distinct wallets that traded the token during the latest 4h window. | 
**unique_wallet_history_4h** | **f64** | Number of distinct wallets that traded the token during the previous 4h window used for comparison. | 
**unique_wallet_4h_change_percent** | **f64** | Percentage change in distinct trading wallets versus the previous 4h window. | 
**trade_4h** | **f64** | Total trade count during the latest 4h window. | 
**trade_history_4h** | **f64** | Total trade count during the previous 4h window used for comparison. | 
**trade_4h_change_percent** | **f64** | Percentage change in total trade count versus the previous 4h window. | 
**sell_4h** | **f64** | Sell-side trade count during the latest 4h window. | 
**sell_history_4h** | **f64** | Sell-side trade count during the previous 4h window used for comparison. | 
**sell_4h_change_percent** | **f64** | Percentage change in sell-side trade count versus the previous 4h window. | 
**buy_4h** | **f64** | Buy-side trade count during the latest 4h window. | 
**buy_history_4h** | **f64** | Buy-side trade count during the previous 4h window used for comparison. | 
**buy_4h_change_percent** | **f64** | Percentage change in buy-side trade count versus the previous 4h window. | 
**volume_4h** | **f64** | Total traded token volume during the latest 4h window. | 
**volume_4h_usd** | **f64** | Total traded USD volume during the latest 4h window. | 
**volume_history_4h** | **f64** | Total traded token volume during the previous 4h window used for comparison. | 
**volume_history_4h_usd** | **f64** | Total traded USD volume during the previous 4h window used for comparison. | 
**volume_4h_change_percent** | **f64** | Percentage change in total traded token volume versus the previous 4h window. | 
**volume_buy_4h** | **f64** | Buy-side token volume during the latest 4h window. | 
**volume_buy_4h_usd** | **f64** | Buy-side USD volume during the latest 4h window. | 
**volume_buy_history_4h** | **f64** | Buy-side token volume during the previous 4h window used for comparison. | 
**volume_buy_history_4h_usd** | **f64** | Buy-side USD volume during the previous 4h window used for comparison. | 
**volume_buy_4h_change_percent** | **f64** | Percentage change in buy-side token volume versus the previous 4h window. | 
**volume_sell_4h** | **f64** | Sell-side token volume during the latest 4h window. | 
**volume_sell_4h_usd** | **f64** | Sell-side USD volume during the latest 4h window. | 
**volume_sell_history_4h** | **f64** | Sell-side token volume during the previous 4h window used for comparison. | 
**volume_sell_history_4h_usd** | **f64** | Sell-side USD volume during the previous 4h window used for comparison. | 
**volume_sell_4h_change_percent** | **f64** | Percentage change in sell-side token volume versus the previous 4h window. | 
**unique_wallet_6h** | Option<**f64**> | Number of distinct wallets that traded the token during the latest 6h window. | [optional]
**unique_wallet_history_6h** | Option<**f64**> | Number of distinct wallets that traded the token during the previous 6h window used for comparison. | [optional]
**unique_wallet_6h_change_percent** | Option<**f64**> | Percentage change in distinct trading wallets versus the previous 6h window. | [optional]
**trade_6h** | Option<**f64**> | Total trade count during the latest 6h window. | [optional]
**trade_history_6h** | Option<**f64**> | Total trade count during the previous 6h window used for comparison. | [optional]
**trade_6h_change_percent** | Option<**f64**> | Percentage change in total trade count versus the previous 6h window. | [optional]
**sell_6h** | Option<**f64**> | Sell-side trade count during the latest 6h window. | [optional]
**sell_history_6h** | Option<**f64**> | Sell-side trade count during the previous 6h window used for comparison. | [optional]
**sell_6h_change_percent** | Option<**f64**> | Percentage change in sell-side trade count versus the previous 6h window. | [optional]
**buy_6h** | Option<**f64**> | Buy-side trade count during the latest 6h window. | [optional]
**buy_history_6h** | Option<**f64**> | Buy-side trade count during the previous 6h window used for comparison. | [optional]
**buy_6h_change_percent** | Option<**f64**> | Percentage change in buy-side trade count versus the previous 6h window. | [optional]
**volume_6h** | Option<**f64**> | Total traded token volume during the latest 6h window. | [optional]
**volume_6h_usd** | Option<**f64**> | Total traded USD volume during the latest 6h window. | [optional]
**volume_history_6h** | Option<**f64**> | Total traded token volume during the previous 6h window used for comparison. | [optional]
**volume_history_6h_usd** | Option<**f64**> | Total traded USD volume during the previous 6h window used for comparison. | [optional]
**volume_6h_change_percent** | Option<**f64**> | Percentage change in total traded token volume versus the previous 6h window. | [optional]
**volume_buy_6h** | Option<**f64**> | Buy-side token volume during the latest 6h window. | [optional]
**volume_buy_6h_usd** | Option<**f64**> | Buy-side USD volume during the latest 6h window. | [optional]
**volume_buy_history_6h** | Option<**f64**> | Buy-side token volume during the previous 6h window used for comparison. | [optional]
**volume_buy_history_6h_usd** | Option<**f64**> | Buy-side USD volume during the previous 6h window used for comparison. | [optional]
**volume_buy_6h_change_percent** | Option<**f64**> | Percentage change in buy-side token volume versus the previous 6h window. | [optional]
**volume_sell_6h** | Option<**f64**> | Sell-side token volume during the latest 6h window. | [optional]
**volume_sell_6h_usd** | Option<**f64**> | Sell-side USD volume during the latest 6h window. | [optional]
**volume_sell_history_6h** | Option<**f64**> | Sell-side token volume during the previous 6h window used for comparison. | [optional]
**volume_sell_history_6h_usd** | Option<**f64**> | Sell-side USD volume during the previous 6h window used for comparison. | [optional]
**volume_sell_6h_change_percent** | Option<**f64**> | Percentage change in sell-side token volume versus the previous 6h window. | [optional]
**unique_wallet_8h** | **f64** | Number of distinct wallets that traded the token during the latest 8h window. | 
**unique_wallet_history_8h** | **f64** | Number of distinct wallets that traded the token during the previous 8h window used for comparison. | 
**unique_wallet_8h_change_percent** | **f64** | Percentage change in distinct trading wallets versus the previous 8h window. | 
**trade_8h** | **f64** | Total trade count during the latest 8h window. | 
**trade_history_8h** | **f64** | Total trade count during the previous 8h window used for comparison. | 
**trade_8h_change_percent** | **f64** | Percentage change in total trade count versus the previous 8h window. | 
**sell_8h** | **f64** | Sell-side trade count during the latest 8h window. | 
**sell_history_8h** | **f64** | Sell-side trade count during the previous 8h window used for comparison. | 
**sell_8h_change_percent** | **f64** | Percentage change in sell-side trade count versus the previous 8h window. | 
**buy_8h** | **f64** | Buy-side trade count during the latest 8h window. | 
**buy_history_8h** | **f64** | Buy-side trade count during the previous 8h window used for comparison. | 
**buy_8h_change_percent** | **f64** | Percentage change in buy-side trade count versus the previous 8h window. | 
**volume_8h** | **f64** | Total traded token volume during the latest 8h window. | 
**volume_8h_usd** | **f64** | Total traded USD volume during the latest 8h window. | 
**volume_history_8h** | **f64** | Total traded token volume during the previous 8h window used for comparison. | 
**volume_history_8h_usd** | **f64** | Total traded USD volume during the previous 8h window used for comparison. | 
**volume_8h_change_percent** | **f64** | Percentage change in total traded token volume versus the previous 8h window. | 
**volume_buy_8h** | **f64** | Buy-side token volume during the latest 8h window. | 
**volume_buy_8h_usd** | **f64** | Buy-side USD volume during the latest 8h window. | 
**volume_buy_history_8h** | **f64** | Buy-side token volume during the previous 8h window used for comparison. | 
**volume_buy_history_8h_usd** | **f64** | Buy-side USD volume during the previous 8h window used for comparison. | 
**volume_buy_8h_change_percent** | **f64** | Percentage change in buy-side token volume versus the previous 8h window. | 
**volume_sell_8h** | **f64** | Sell-side token volume during the latest 8h window. | 
**volume_sell_8h_usd** | **f64** | Sell-side USD volume during the latest 8h window. | 
**volume_sell_history_8h** | **f64** | Sell-side token volume during the previous 8h window used for comparison. | 
**volume_sell_history_8h_usd** | **f64** | Sell-side USD volume during the previous 8h window used for comparison. | 
**volume_sell_8h_change_percent** | **f64** | Percentage change in sell-side token volume versus the previous 8h window. | 
**unique_wallet_12h** | Option<**f64**> | Number of distinct wallets that traded the token during the latest 12h window. | [optional]
**unique_wallet_history_12h** | Option<**f64**> | Number of distinct wallets that traded the token during the previous 12h window used for comparison. | [optional]
**unique_wallet_12h_change_percent** | Option<**f64**> | Percentage change in distinct trading wallets versus the previous 12h window. | [optional]
**trade_12h** | Option<**f64**> | Total trade count during the latest 12h window. | [optional]
**trade_history_12h** | Option<**f64**> | Total trade count during the previous 12h window used for comparison. | [optional]
**trade_12h_change_percent** | Option<**f64**> | Percentage change in total trade count versus the previous 12h window. | [optional]
**sell_12h** | Option<**f64**> | Sell-side trade count during the latest 12h window. | [optional]
**sell_history_12h** | Option<**f64**> | Sell-side trade count during the previous 12h window used for comparison. | [optional]
**sell_12h_change_percent** | Option<**f64**> | Percentage change in sell-side trade count versus the previous 12h window. | [optional]
**buy_12h** | Option<**f64**> | Buy-side trade count during the latest 12h window. | [optional]
**buy_history_12h** | Option<**f64**> | Buy-side trade count during the previous 12h window used for comparison. | [optional]
**buy_12h_change_percent** | Option<**f64**> | Percentage change in buy-side trade count versus the previous 12h window. | [optional]
**volume_12h** | Option<**f64**> | Total traded token volume during the latest 12h window. | [optional]
**volume_12h_usd** | Option<**f64**> | Total traded USD volume during the latest 12h window. | [optional]
**volume_history_12h** | Option<**f64**> | Total traded token volume during the previous 12h window used for comparison. | [optional]
**volume_history_12h_usd** | Option<**f64**> | Total traded USD volume during the previous 12h window used for comparison. | [optional]
**volume_12h_change_percent** | Option<**f64**> | Percentage change in total traded token volume versus the previous 12h window. | [optional]
**volume_buy_12h** | Option<**f64**> | Buy-side token volume during the latest 12h window. | [optional]
**volume_buy_12h_usd** | Option<**f64**> | Buy-side USD volume during the latest 12h window. | [optional]
**volume_buy_history_12h** | Option<**f64**> | Buy-side token volume during the previous 12h window used for comparison. | [optional]
**volume_buy_history_12h_usd** | Option<**f64**> | Buy-side USD volume during the previous 12h window used for comparison. | [optional]
**volume_buy_12h_change_percent** | Option<**f64**> | Percentage change in buy-side token volume versus the previous 12h window. | [optional]
**volume_sell_12h** | Option<**f64**> | Sell-side token volume during the latest 12h window. | [optional]
**volume_sell_12h_usd** | Option<**f64**> | Sell-side USD volume during the latest 12h window. | [optional]
**volume_sell_history_12h** | Option<**f64**> | Sell-side token volume during the previous 12h window used for comparison. | [optional]
**volume_sell_history_12h_usd** | Option<**f64**> | Sell-side USD volume during the previous 12h window used for comparison. | [optional]
**volume_sell_12h_change_percent** | Option<**f64**> | Percentage change in sell-side token volume versus the previous 12h window. | [optional]
**unique_wallet_24h** | **f64** | Number of distinct wallets that traded the token during the latest 24h window. | 
**unique_wallet_history_24h** | **f64** | Number of distinct wallets that traded the token during the previous 24h window used for comparison. | 
**unique_wallet_24h_change_percent** | **f64** | Percentage change in distinct trading wallets versus the previous 24h window. | 
**trade_24h** | **f64** | Total trade count during the latest 24h window. | 
**trade_history_24h** | **f64** | Total trade count during the previous 24h window used for comparison. | 
**trade_24h_change_percent** | **f64** | Percentage change in total trade count versus the previous 24h window. | 
**sell_24h** | **f64** | Sell-side trade count during the latest 24h window. | 
**sell_history_24h** | **f64** | Sell-side trade count during the previous 24h window used for comparison. | 
**sell_24h_change_percent** | **f64** | Percentage change in sell-side trade count versus the previous 24h window. | 
**buy_24h** | **f64** | Buy-side trade count during the latest 24h window. | 
**buy_history_24h** | **f64** | Buy-side trade count during the previous 24h window used for comparison. | 
**buy_24h_change_percent** | **f64** | Percentage change in buy-side trade count versus the previous 24h window. | 
**volume_24h** | **f64** | Total traded token volume during the latest 24h window. | 
**volume_24h_usd** | **f64** | Total traded USD volume during the latest 24h window. | 
**volume_history_24h** | **f64** | Total traded token volume during the previous 24h window used for comparison. | 
**volume_history_24h_usd** | **f64** | Total traded USD volume during the previous 24h window used for comparison. | 
**volume_24h_change_percent** | **f64** | Percentage change in total traded token volume versus the previous 24h window. | 
**volume_buy_24h** | **f64** | Buy-side token volume during the latest 24h window. | 
**volume_buy_24h_usd** | **f64** | Buy-side USD volume during the latest 24h window. | 
**volume_buy_history_24h** | **f64** | Buy-side token volume during the previous 24h window used for comparison. | 
**volume_buy_history_24h_usd** | **f64** | Buy-side USD volume during the previous 24h window used for comparison. | 
**volume_buy_24h_change_percent** | **f64** | Percentage change in buy-side token volume versus the previous 24h window. | 
**volume_sell_24h** | **f64** | Sell-side token volume during the latest 24h window. | 
**volume_sell_24h_usd** | **f64** | Sell-side USD volume during the latest 24h window. | 
**volume_sell_history_24h** | **f64** | Sell-side token volume during the previous 24h window used for comparison. | 
**volume_sell_history_24h_usd** | **f64** | Sell-side USD volume during the previous 24h window used for comparison. | 
**volume_sell_24h_change_percent** | **f64** | Percentage change in sell-side token volume versus the previous 24h window. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


