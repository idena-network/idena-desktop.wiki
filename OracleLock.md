# `OracleLock` smart contract

The smart contract blocks `iDNA` until the specified oracle voting result is known.
Once the voting at the referenced `OracleVoting` smart contract is finished anyone can call `CheckOracleVoting` and then `Push` method which sends the blocked coins to one of the two addresses:
- `Success address` if the result on the `OracleVoting` smart contract matches the expected `Value`
- `Fail address` in all other cases

## Methods

### `deploy` method
```
...
```
### `checkOracleVoting` method
```
...
```

### `push` method
```
...
```

### `terminate` method
```
...
```



