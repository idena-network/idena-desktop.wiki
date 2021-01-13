# `OracleLock` smart contract

The smart contract blocks `iDNA` until the specified oracle voting result is known. 
Once the voting at the referenced `OracleVoting` smart contract is finished anyone can call `CheckOracleVoting` and then `Push` method which sends the blocked coins to one of the two addresses:
- `Success address` if the result on the `OracleVoting` smart contract matches the expected `Value`
- `Fail address` in all other cases
Both addresses have to be specified beforehand.

## Use case
The contractor promises to complete the work by a certain date. The customer creates an oracle voting in order for oracles to vote in the future whether the work is done. The customer blocks the money on the `OracleLock` contract. If the result of oracle voting confirms that the work is done, the money is transferred to the contractor. Otherwise, the money is sent back to the customer.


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



