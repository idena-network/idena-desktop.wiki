# Idena smart contracts

_Note: Currently only predefined smart contracts available (see below)._

### Gas and Transaction fee

In addition to normal transaction fee a gas consumption has to be paid when a smart contract is called. 
User can call an estimation method (see below) to get an expected amount of gas that will be consumed by the smart contract.

```json
 "result": {    
    "gasCost": "0.416",
    "txFee": "0.56"
  }
```

Maximum transaction fee `maxFee` parameter must cover a sum of `txFee` and `gasCost`. 

`GasCost` is calculated as a total amount of gas consumed by the smart contract operations multiplied to the current `GasPrice`.
`GasPrice` is calculated automatically by the protocol as following: `GasPrice`= `0.01`/`NetworkSize`.

### Smart contract stake

In order to deploy a new Idena smart contract stake must be locked. User has the `Amount` parameter when `DeployTx` transaction is called. If the specified amount is less than a minimum stake then error message will be returned.

```json
  "error": {
    "code": -32000,
    "message": "invalid amount"
  }
```
Minimum smart contract stake is calculated as `GasPrice` * `3000000`

50% of the stake will be refunded to its creator once the smart contract is terminated. 

### Smart contract termination

The contract might be terminated according to its internal rules. 

For instance `OracleVoting` smart contract can be terminated after a termination delay once the public voting is finished. Termination delay is proportional to the amount of coins blocked at the smart contract stake. Termination delay, days = `round( (NetworkSize * Stake) ^ 1/3 )`

## Predefined smart contracts

Currently only predefined smart contracts available to deploy. 
`CodeHash` represents the algorithm of a predefined smart contract:

* `0x01`: TimeLock
* `0x02`: OracleVoting 
* `0x03`: OracleLock
* `0x04`: RefundableOracleLock
* `0x05`: Multisig

### Smart contracts transactions
* `DeployTx`: Create smart contract
* `CallTx`: Call method of the smart contract
* `TerminateTx`: Delete smart contract and refund 50% of the locked stake

### Smart contracts transaction receipt
`TxReceipt` indicates result of mined smart contract transaction `DeployTx`, `CallTx` or `TerminateTx`

```json
{
    "contract": "0xa9694569a6efe69f156a9f457bbd2163c78e4ef4",
    "method": "transfer",
    "success": true,
    "gasUsed": 382,
    "txHash": "0x7d48995a8f6a22e4d060a9471adc22e88e5303bb1129bf6c7a250438f370c5b5",
    "error": "",
    "gasCost": "114.6",
    "txFee": "17.7"
}
```
* `Contract`: address of the smart contract
* `Method`: called method of the smart contract
* `Success`: whether transaction changed the state or not
* `gasUsed`: amount of gas used
* `txHash`: smart contract transaction hash
* `Error`: error text
* `gasCost`: gas cost, iDNA
* `txFee`: transaction fee, iDNA

## Idena node RPC

Smart contract methods have a dynamic list of parameters `args` represented as following array:
```
[{"index":0, "format":"hex", "value" : "0x11"}, {"index":1, "format":"uint64", "value" : "11"}...],
```
* `Index`: index of parameter
* `Format`: format of parameter `byte`, `uint64`, `string`, `bigint`, `hex` (default), `dna` (float representation). 
* `Value`: parameter value interpreted according to the specified format

Example:
```
curl -X POST --data '{
                       "jsonrpc":"2.0", 
                       "key":"myAPIkey",
                       "id":1,
                       "method":"contract_call",
                       "params": [
                         {
                           "from": "0x...",
                           "contract": "0x...",
                           "method": "transfer",
                           "args": [
                             {
                               "index": 0,
                               "format": "hex",
                               "value": "0xcbb98....91"
                             },
                             {
                               "index": 1,
                               "format": "dna",
                               "value": "1000"
                             }
                           ]  
                         }
                       ]
                     }' 
```

### `contract_deploy` and `contract_estimateDeploy` methods
Method `contract_deploy` creates `DeployTx` transaction to deploy a smart contract specified by `CodeHash`. Use `contract_estimateDeploy` to estimate gas consumption of the `contract_deploy` transaction.

**Parameters:**
* `From`: sender address
* `CodeHash`: predefined smart contract code
* `Amount`: amount of coins that will be blocked at the smart contract stake
* `Args`: dynamic list of parameters relevant to the specified smart contract
* `maxFee`: not used for `contract_estimateDeploy`

### `contract_call` and `contract_estimateCall` methods
Method `contract_call` creates `CallTx` transaction to call a smart contract's method. Use `contract_estimateCall` method to estimate gas consumption of the `contract_call` transaction.

**Parameters:**
* `From`: sender address
* `Contract`: smart contract address
* `Method`: smart contract's method to call
* `Amount`: amount of coins transferred to the smart contract address
* `Args`: dynamic list of parameters relevant to specified smart contract's method
* `BroadcastBlock`: block number when a postponed transaction should be published by the node

### `contract_terminate` and `contract_estimateTerminate` methods
Method `contract_terminate` creates `TerminateTx` transaction to terminate the smart contract. Use `contract_estimateTerminate` method to estimates gas consumption of the `contract_terminate` transaction.


**Parameters:**
* `From`: sender address
* `Contract`: smart contract address
* `Args`: dynamic list of parameters relevant to specified smart contract's method

### `contractcontract_readData` method

Returns requested data of the smart contract's state. 

**Parameters:**
* `Contract`: smart contract address
* `Key`: key of the requested data
* `Format`: data format

### `contract_readonlyCall` method

Calls specified smart contract's method without changing the state. 

**Parameters:**
* `Contract`: smart contract address
* `Method`: key of the requested data
* `Format`: data format
* `Args`: dynamic list of parameters

### `contract_getStake` method

Returns amount of coins blocked at the stake of the smart contract

**Parameters:**
* `Contract`: smart contract address

### `bcn_txReceipt` method

Returns receipt of the specified transaction

**Parameters:**
* `Hash`: transaction hash

### `contract_events` method

Returns the list of events of the specified smart contract

**Parameters:**
* `Contract`: smart contract address

### `contract_subscribeToEvent` and `contract_unsubscribeFromEvent` methods

Subscribes/unsubscribes from the specified event of the smart contract

**Parameters:**
* `Contract`: smart contract address
* `Event`: event name
