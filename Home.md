## Development

- `./vendor/bin/sail up`
- `./vendor/bin/sail artisan migrate:fresh`
- `./vendor/bin/sail artisan binance:import`

## Usage

- The [app/Console/Commands/BinanceImport.php](https://github.com/souhailmerroun-poc/binance-historical-data/blob/f561c4c5d5d59757401afcd7488f7ed6ea972780/app/Console/Commands/BinanceImport.php#L40-L71) 

- that you can execute with `./vendor/bin/sail artisan binance:import` 

- fill the database [database/migrations/2021_10_15_200843_create_klines_table.php](https://github.com/souhailmerroun-poc/binance-historical-data/blob/f561c4c5d5d59757401afcd7488f7ed6ea972780/database/migrations/2021_10_15_200843_create_klines_table.php#L16-L32) using [app/Models/Kline.php](https://github.com/souhailmerroun-poc/binance-historical-data/blob/f561c4c5d5d59757401afcd7488f7ed6ea972780/app/Models/Kline.php#L8)

- then using [routes/web.php ](https://github.com/souhailmerroun-poc/binance-historical-data/blob/f561c4c5d5d59757401afcd7488f7ed6ea972780/routes/web.php#L19) we display [resources/views/symbols/show.blade.php](https://github.com/souhailmerroun-poc/binance-historical-data/blob/f561c4c5d5d59757401afcd7488f7ed6ea972780/resources/views/symbols/show.blade.php#L14)