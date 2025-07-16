## Currency Management

## Base currency
Base currency impacts destination_amount_in_base_currency and source_amount_in_base_currency from the transaction table, which represent the amount converted to the base currency (if the transaction is not in the base currency)

You can set your base currency via the configuration environment: 

`CURRENCY_CONFIG_BASE_CURRENCY=USD` - will set the base currency to USD

`CURRENCY_CONFIG_BASE_CURRENCY=EUR` - will set the base currency to EUR

## Exchange rates
Exchange rates are automatically updated every day at 12:10 UTC