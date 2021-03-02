# Idena smart contracts

## General information

_Note: Currently only predefined smart contracts available (see [below](#predefined-smart-contracts))._

### Gas and Transaction fee

In addition to transaction fee per byte a gas consumption has to be paid when a smart contract is called. 

Transaction fee and gas charged when calling the following [RPC methods](#idena-node-rpc) for smart contracts:
* `contract_deploy`
* `contract_call`
* `contract_terminate`

### `maxFee` parameter

Maximum transaction fee `maxFee` parameter must cover a sum of `txFee`+`gasCost`. 

`GasCost` is calculated as a total amount of gas consumed by the smart contract operations multiplied to the current `GasPrice`.

You can use estimation methods (see [below](#idena-node-rpc)) to get an expected amount of gas that will be consumed by the smart contract:
* `contract_estimateDeploy`
* `contract_estimateCall`
* `contract_estimateTerminate`

Response example:

```js
 "result": {   
    ...
    "gasCost": "0.416",
    "txFee": "0.56"
  }
```

The `maxFee` parameter can be omitted when calling estimation methods. 

### GasPrice

`GasPrice` is calculated automatically by the protocol. The minimum `GasPrice` is: `GasPrice`= `0.01`/`NetworkSize`.

The [`bcn_feePerGas`](#bcn_feePerGas-method) method should be called to get the current `GasPrice`.

Example: 
```js
{
  "result": 1651527663100 //0.0000016515276631 iDNA
}
```

### Smart contract stake

In order to deploy a new Idena smart contract stake must be locked. The `amount` parameter has to be specified to lock the stake when `DeployTx` transaction is called. If the specified amount is less than a minimum stake then error message will be returned.

```json
  "error": {
    "code": -32000,
    "message": "invalid amount"
  }
```
Minimum smart contract stake is calculated as `GasPrice` * `3000000`

50% of the stake will be refunded to its creator once the smart contract is terminated. 

### Smart contract termination

Termination of the smart contract removes all smart contract data from the state. 50% of the stake is burnt. Another 50% of the stake transferred to the creator of the smart contract.

The contract might be terminated according to its internal rules. 

For instance `OracleVoting` smart contract can be terminated after a termination delay once the public voting is finished. Termination delay is proportional to the amount of coins blocked at the smart contract stake. Termination delay, days = `round( (NetworkSize * Stake) ^ 1/3 )`

### Predefined smart contracts

Currently only predefined smart contracts available to deploy. You can find the code of the smart contracts [here](https://github.com/idena-network/idena-go/tree/master/vm/embedde). 

`CodeHash` represents the algorithm of a predefined smart contract:

* `0x01`: [TimeLock](https://github.com/idena-network/idena-desktop/wiki/TimeLock)
* `0x02`: OracleVoting (integrated into Idena app)
* `0x03`: [OracleLock](https://github.com/idena-network/idena-desktop/wiki/OracleLock)
* `0x04`: [RefundableOracleLock](https://github.com/idena-network/idena-desktop/wiki/RefundableOracleLock)
* `0x05`: [Multisig](https://github.com/idena-network/idena-desktop/wiki/Multisig)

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

### Smart contract address

You can calculate the address of the smart contract before it will be deployed as [following](https://github.com/idena-network/idena-rpc/blob/master/src/Components/Contracts.js#L315):

```js
      const addr = toBuffer(hexToUint8Array(state.address));
      const epoch = int16ToBuffer(parseInt(state.epoch));
      const nonce = int32ToBuffer(parseInt(state.nonce));
      const res = [...addr, ...epoch, ...nonce];
      const hash = sha3.keccak_256.array(res);
      response.address = toHexString(hash.slice(hash.length - 20), true);
```
* `addr`: sender address 
* `epoch`: epoch when the smart contract will be deployed
* `nonce`: nonce of the deploy transaction

Example:
```json
{
  "address": "0x6f73b00d873fc21c4ca2f44bfb20653768dbd48e",
  "epoch": "1",
  "nonce": "2"
}
{
  "address": "0x39bd250ac33f24b32af705617c0b46ead3c8f7c5"
}
```

## Idena node RPC

Smart contract methods may have a dynamic list of parameters `args` that is specific to each smart contract:
```
[
  {
    "index": 0, 
    "format": "hex", 
    "value" : "0x11"
  }, 
  {
    "index": 1, 
    "format": "uint64", 
    "value" : "11"
  }
]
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
* `from`: sender address
* `codeHash`: predefined smart contract code
* `amount`: amount of coins that will be blocked at the smart contract stake
* `args`: dynamic list of parameters relevant to the specified smart contract
* `maxFee`: must cover a sum of `txFee`+`gasCost` (see [more about `maxFee`](#gas-and-transaction-fee))


**Example:**
```json
{
  "method": "contract_estimateDeploy",
  "params": [
    {
      "from": "<address>",
      "codeHash": "0x01",
      "amount": 1100,
      "maxFee": 1,
      "args": [
        {
          "index": 0,
          "format": "uint64",
          "value": "0"
        }
      ]
    }
  ],
  "id": 1,
  "key": "<key>"
}
```

### `contract_call` and `contract_estimateCall` methods
Method `contract_call` creates `CallTx` transaction to call a smart contract's method. Use `contract_estimateCall` method to estimate gas consumption of the `contract_call` transaction.

**Parameters:**
* `from`: sender address
* `contract`: smart contract address
* `method`: smart contract's method to call
* `amount`: amount of coins transferred to the smart contract address
* `args`: dynamic list of parameters relevant to specified smart contract's method
* `broadcastBlock`: block number when a postponed transaction should be published by the node


**Example:**
```
{
{
  "method": "contract_estimateCall",
  "params": [
    {
      "from": "<sender address>",
      "contract": "<smart contract address>",
      "method": "transfer",
      "amount": 123,
      "maxFee": 1,
      "args": [
        {
          "index": 0,
          "format": "hex",
          "value": "<address>"
        },
        {
          "index": 1,
          "format": "dna",
          "value": "123"
        }
      ]
    }
  ],
  "id": 1,
  "key": "<key>"
}
```

### `contract_terminate` and `contract_estimateTerminate` methods
Method `contract_terminate` creates `TerminateTx` transaction to terminate the smart contract. Use `contract_estimateTerminate` method to estimates gas consumption of the `contract_terminate` transaction.


**Parameters:**
* `from`: sender address
* `contract`: smart contract address
* `args`: dynamic list of parameters relevant to specified smart contract's method

**Example:**
```
{
  "method": "contract_estimateTerminate",
  "params": [
    {
      "from": "<sender address>",
      "contract": "<smart contract address>",
      "maxFee": 1,
      "args": [
        {
          "index": 0,
          "format": "hex",
          "value": "<Destination address>"
        }
      ]
    }
  ]
}
```

### `contract_readData` method

Returns requested data of the smart contract's state. 

**Parameters:**
* `contract`: smart contract address
* `key`: key of the requested data
* `format`: data format

**Example:**
```
{
  "method": "contract_readData",
  "params": [
    "<smart contract address>",
    "key",
    "hex"
  ]
}
```

### `contract_iterateMap` method

Returns requested array data (`map`) of the smart contract's state and continuation token to iterate the data.

**Parameters:**
* `contract`: smart contract address
* `map`: the name of the requested array data (see maps available for the specific smart contract)
* `continuationToken`: iteration token should be `null` for the first call
* `keyFormat`: key format of the requested array data
* `valueFormat`: data format of the requested array data

**Example:**
```js
{
  "method": "contract_iterateMap",
  "params": [
    "<smart contract address>",
    "addr", //map name
    null, //continuationToken
    "hex", //keyFormat
    "hex", //valueFormat
    10
  ]
}
```

### `contract_readMap` method

Returns requested value for the given key from the array data (`map`) of the smart contract's state.

**Parameters:**
* `contract`: smart contract address
* `map`: the name of the requested array data (see maps available for the specific smart contract)
* `key`: key of the requested array data
* `valueFormat`: data format of the requested array data

**Example:**
```js
{
  "method": "contract_readMap",
  "params": [
    "<smart contract address>",
    "addr",
    "0x725....70", //key in the array data
    "hex"
  ]
}
```


### `contract_readonlyCall` method

Calls specified smart contract's method without changing the state. 

**Parameters:**
* `contract`: smart contract address
* `method`: key of the requested data
* `format`: data format
* `args`: dynamic list of parameters

**Example:**
```
{
  "method": "contract_readonlyCall",
  "params": [
    {
      "contract": "<smart contract address>",
      "method": "getHash",
      "format": "hex",
      "args": [
        {
          "index": 0,
          "format": "hex",
          "value": "123"
        }
      ]
    }
  ]
}
```

### `contract_getStake` method

Returns amount of coins blocked at the stake of the smart contract

**Parameters:**
* `Contract`: smart contract address

**Example:**
```
{
  "method": "contract_getStake",
  "params": [
    "<smart contract address>"
  ]
}
```

### `bcn_txReceipt` method

Returns receipt of the specified transaction

**Parameters:**
* `hash`: transaction hash

**Example:**
```
{
  "method": "bcn_txReceipt",
  "params": [
    "<transaction hash>"
  ]
}
```

**Response example:**

```js
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "contract": "...",
    "method": "...",
    "success": false,
    "gasUsed": 200,
    "txHash": "0x217...",
    "error": "index out of range",
    "gasCost": "0.00032916392364",
    "txFee": "0.002320605661662"
  }
}
```

**Errors:**
* `index out of range`: `args` array has a missing element with required `index`. 



### `contract_events` method

Returns the list of events of the specified smart contract

**Parameters:**
* `contract`: smart contract address

**Example:**
```
{
  "method": "contract_events",
  "params": [
    {
      "contract": "<smart contract address>"
    }
  ]
}
```

### `contract_subscribeToEvent` and `contract_unsubscribeFromEvent` methods

Subscribes/unsubscribes from the specified event of the smart contract

**Parameters:**
* `contract`: smart contract address
* `event`: event name

**Example:**
```
{
  "method": "contract_subscribeToEvent",
  "params": [
    "<smart contract address>",
    "<event name>"
  ]
}
```

### `bcn_feePerGas` method

The method returns the current `GasPrice`. 

**Example:**
```
{
  "method": "bcn_feePerGas",
  "params": [],
  "id": 1,
  "key": "<API key>"
}
```