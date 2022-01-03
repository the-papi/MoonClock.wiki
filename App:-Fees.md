Fees is an application that shows current fees in [Mempool](https://mempool.space/) required to pay if you want your transaction to be confirmed as soon as possible. There are two values. Average to get into the next block candidate and average to get into the second block candidate.

This is a minimum you must specify in your conf.py
```
{
  'name': 'fees',
},
```

This is an example of other parameters you can configure. Look into [Configuration](Configuration) to see all possibilities.
```
{
  'name': 'fees',
  'duration': 60,
  'update_frequency': '5',
},
```

