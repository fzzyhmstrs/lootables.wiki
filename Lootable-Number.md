Lootable Numbers are similar to vanilla [Number Providers](https://minecraft.wiki/w/Loot_table#Number_provider), but provide more internal utilities and offer distributions not available normally. Specialized providers like score and storage are not available. The numbers that share parity with vanilla number providers use the exact same JSON formatting, so you may treat them like vanilla Number Providers if you wish.

All values shown below are just examples. Any integer or float value can be used except where noted.

### Constant
Returns the same value every time. This is used if you inline the value like `"key": 10`.

#### Inline
```json
"key": 1
```

#### Full
```json
"key": {
  "value": 14.5
}
```

### Uniform
Returns a number between min and max with a uniform distribution.
```json
"key": {
  "min": 12,
  "max": 24
}
```

### Binomial
Returns a number based on the binomial distribution with the given sample size and experiment probability.
* "n" must be `>=0` and an integer
* "p" must be `0-1` float
```json
"key": {
  "n": 10
  "p": 0.5
}
```

### Triangular
Returns a number between a and b with a triangular distribution; b is the "max" end of the triangle. If you want a reverse triangle (smaller number more likely), make a greater than b.
```json
"key": {
  "a": 1
  "b": 4
}
```

### Either-Or
Returns either one number or another, weighted towards the first number either equally or an optionally defined amount.
* "weight" must be `0-1` float. 0.8 will make "either" roll 80% of the time, "or" 20%
```json
"key": {
  "either": 1
  "or": 5
  "weight": 0.75
}
```