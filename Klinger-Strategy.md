# Klinger Strategy

Comandos para ejecutar backtesting y generar gráficos de velas

## Descargar la data para poder ejecutar los tests

**Argumentos:**
- **-t:** indica las velas a descargar. Ejemplo: 1m 5m 4h 1d.
- **--data-format-ohlcv:** Forma de almacenar la data. Ejemplo: hdf5.
- **--days:** Cantidad de dias a descargar información. 
```
freqtrade download-data  -c user_data/config.base.json -c user_data/config.strategyKlinger.json -c user_data/config.currencyUSDT.json -c user_data/config.exchangeBinance.json -t 1m 5m 4h 1d --exchange binance --data-format-ohlcv hdf5 --days 100
``` 

- Los resultados se guardan en ```/user_data/data```


## Ejecución de los test de estrategias

**Argumentos:**
- **--strategy-list:** Lista de estrategias a testear.
- **--timerange:** Fechas a ejecutar los test, en el caso de que no este se hace por el periodo de la data.
- **--export:** Indica que exportara los datos.
- **-i:** Velas con las que se ejecutara el test.
- **--data-format-ohlcv:** Forma de almacenar la data. Ejemplo hdf5.
```
freqtrade backtesting  --strategy-list StrategyKlinger  -c user_data/config.base.json -c user_data/config.strategyKlinger.json -c user_data/config.currencyUSDT.json -c user_data/config.exchangeBinance.json --export=trades -i 5m --data-format-ohlcv hdf5
``` 

## Graficas

**Argumentos:**
- **--strategy-list:** Lista de estrategias a testear.
- **--pairs:** indica los pares a generar graficos. En el caso de no ponerlo, genera un archivo por cada par.
- **-i:** Con que velas se genera el grafico.
- **--indicators2:** Indicadores a mostrar en la tercera parte inferior del grafico.
- **-s:** Estrategia a aplicar.

```
freqtrade plot-dataframe  -c user_data/config.base.json -c user_data/config.strategyKlinger.json -c user_data/config.currencyUSDT.json -c user_data/config.exchangeBinance.json -s StrategyKlinger --indicators2 kvo ks --pairs BTC/USDT -i 4h
``` 

- Los resultados se guardan en ```/user_data/plot```



 

 