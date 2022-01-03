Crypto is an application that shows the current price of any cryptocurrency supported by CoinGecko. You can find the list of supported coins at [Coingecko API Documentaion](https://www.coingecko.com/en/api/documentation)

This is a minimum you must specify in your conf.py
```
{
    'name': 'crypto',
    'crypto': 'bitcoin',
    'base_currency': 'usd',
},
```

These are examples of other parameters you can configure. Look into [Configuration](Configuration) to see all possibilities.

```
{
    'name': 'crypto',
    'crypto': 'cardano',
    'base_currency': 'sats',
    'update_frequency': 60,
    'duration': 300,
},
```

```
{
    'name': 'crypto',
    'crypto': 'ethereum',
    'base_currency': 'btc',
    'update_frequency': 60,
    'duration': 300,
    'align': 'center',
},
```

```
{
    'name': 'crypto',
    'crypto': 'polkadot',
    'base_currency': 'usd',
    'update_frequency': 60,
    'duration': 300,
    'align': 'left',

},
```


