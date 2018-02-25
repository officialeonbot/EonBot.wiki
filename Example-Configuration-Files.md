Here are examples of properly set config files for reference.

# MAIN CONFIG

```
{
  "main_settings": {
    "credentials_list": [
      {
        "api_key": "your api here",
        "secret": "your secret here"
      },
      {
        "api_key": "your api here",
        "secret": "your secret here"
      },
      {
        "api_key": "your api here",
        "secret": "your secret here"
      }
    ],
    "eonbot_username": "username provided at purchase",
    "eonbot_passcode": "password provided at purchase",
    "bot_cycle_delay": 15,
    "enable_stdout": true,
    "exchange_name": "BINANCE",
    "verbose_logging": true,
    "currency_pairs_to_be_used": [
      {
        "base_currency": {
          "code": "APPC"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "NEO"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "ADA"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "ETC"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "ETH"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "STRAT"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "TRX"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "ICX"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "VEN"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "XLM"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "LSK"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "OMG"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "LTC"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "XRP"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "GAS"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "BCC"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "KMD"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "ADX"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "XVG"
        },
        "counter_currency": {
          "code": "BTC"
        }
      },
      {
        "base_currency": {
          "code": "QTUM"
        },
        "counter_currency": {
          "code": "BTC"
        }
      }
    ],
    "trading_limits": {
      "BTC": 0.1,
      "ETH": 0,
      "BNB": 0,
      "USDT": 0
    }
  },
  "main_overridable_settings": {
    "enable_buying": true,
    "enable_selling": true,
    "min_profit_percentage": 0.75,
    "candle_period": "15m",
    "ema_size": 20,
    "sma_size": 20,
    "rollercoaster_delay_after_order": 0,
    "enable_bag_buster": false,
    "bag_buster_buy_levels": [
      {
        "amount_percent": 100,
        "price_drop_percent": 10
      },
      {
        "amount_percent": 50,
        "price_drop_percent": 50
      }
    ],
    "bag_buster_levels_loop": false,
    "bag_buster_loop_only_last_level": false,
    "buy_strategy": "SPARK",
    "sell_strategy": "BASIC",
    "basic_percentage_to_buy": 4.0,
    "basic_percentage_to_sell": 0.75,
    "low_bb": 25,
    "high_bb": 25,
    "spark_percentage_to_buy": 2.50,
    "spark_percentage_to_sell": 1.25,
    "spark_buy_base_indicator": "EMA",
    "spark_sell_base_indicator": "EMA",
    "spark_dynamic_buy_price": false,
    "spark_dynamic_sell_price": false,
    "rollercoaster_percentage_to_buy": 10,
    "rollercoaster_percentage_to_sell": 10,
    "use_trends_on_buy": true,
    "use_trends_on_sell": true,
          "code": "XMR"
        },
    "use_latest_price_when_buy_price_not_found": false,
    "cancel_open_orders": true,
    "open_orders_cancel_delay": 30,
    "sell_coins_on_start": false,
    "sell_coins_on_loss": false,
    "loss_percentage_to_activate_sell": 40
  }
}
```

# SUBCONFIG

```
{
  "sub_settings": {
    "pingpong_buy_price": 123,
    "pingpong_sell_price": 123,
    "trading_limit": 0.0012
  },
  "sub_overridable_settings": {
    "enable_buying": true,
    "enable_selling": true,
    "min_profit_percentage": 0.85,
    "candle_period": "15m",
    "ema_size": 20,
    "sma_size": 20,
    "rollercoaster_delay_after_order": 0,
    "enable_bag_buster": true,
    "bag_buster_buy_levels": [
      {
        "amount_percent": 100,
        "price_drop_percent": 2.5
      },
      {
        "amount_percent": 100,
        "price_drop_percent": 3.5
      },
      {
        "amount_percent": 100,
        "price_drop_percent": 4.5
      },
      {
        "amount_percent": 100,
        "price_drop_percent": 6.0
      },
      {
        "amount_percent": 100,
        "price_drop_percent": 7.5
      }  
    ],
    "bag_buster_levels_loop": false,
    "bag_buster_loop_only_last_level": false,
    "buy_strategy": "SPARK",
    "sell_strategy": "BASIC",
    "basic_percentage_to_buy": 25,
    "basic_percentage_to_sell": 0.75,
    "low_bb": 25,
    "high_bb": 25,
    "spark_percentage_to_buy": 2.5,
    "spark_percentage_to_sell": 0.85,
    "spark_buy_base_indicator": "EMA",
    "spark_sell_base_indicator": "EMA",
    "spark_dynamic_buy_price": false,
    "spark_dynamic_sell_price": false,
    "rollercoaster_percentage_to_buy": 10,
    "rollercoaster_percentage_to_sell": 10,
    "use_trends_on_buy": true,
    "use_trends_on_sell": true,
    "use_latest_price_when_buy_price_not_found": false,
    "cancel_open_orders": true,
    "open_orders_cancel_delay": 30,
    "sell_coins_on_start": false,
    "sell_coins_on_loss": false,
    "loss_percentage_to_activate_sell": 40
  }
}
```

