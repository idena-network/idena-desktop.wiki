# `RefundableOracleLock` smart contract

The smart contract blocks `iDNA` deposited by multiple users until a decision is made by oracles. It works similarly to `OracleLock`: if the voting result matches the expected value, coins are transferred to address A (if specified), otherwise to address B (if specified). However, a refund is provided to all users if the destination address A or B is not specified or oracle voting fails to reach a consensus. The amount of the refund is equal to the initial deposit or proportional to the initial deposit if the `RefundableOracleLock` address has been funded additionally.


## Use case 1
The contractor promises to complete the work by a certain deadline. The community is ready to fund the work. An oracle voting is created so that oracles at some point in the future confirm whether the work is done. Community members fund the work by depositing money from different wallets to `RefundableOracleLock`. If the result of the oracle voting confirms that the work is done, the money is transferred to the contractor. Otherwise, all contributors get a refund.

## Use case 2 (prediction market)
An oracle voting is created so that oracles at some point in the future confirm the occurrence or non-occurrence of the event. Bets on the occurrence or non-occurrence of the event are locked on two linked RefundableOracleLock contracts. According to the results of the oracle voting, one of the two contracts will be the RefundableOracleLock-winner and the other will be the RefundableOracleLock-loser.
All money locked on the RefundableOracleLock-loser contract is sent to the address of the RefundableOracleLock-winner contract. After that, the money from the RefundableOracleLock-winner is returned to the winning users in the form of a refund in proportion to the bets made.


## RefundableOracleLock states

Default state of the smart contract is `locked`. Once the voting at the referenced `OracleVoting` smart contract is finished anyone can call `Push` method which changes the state as follows:
- `unlocked_success` if the result on the `OracleVoting` smart contract matches the expected `Value` and `Success address` is specified. Coins are sent to the `Success address`.
- `unlocked_failed` if the result on the `OracleVoting` smart contract does not match the expected `Value` and `Fail address` is specified. Coins are sent to the `Fail address`.
- `unlocked_refund` otherwise.

## Methods

### `contract_deploy` and `contract_estimateDeploy` methods

See static parameters for the methods [here](https://github.com/idena-network/idena-desktop/wiki/Idena-smart-contracts#contract_deploy-and-contract_estimatedeploy-methods). 

Dynamic `args` parameter:

0. `OracleVoting` (hex): referred `OracleVoting` smart contract address.
0.  `Value` (byte): expected voting result value on the referred `OracleVoting` smart contract (0, 1, 2...)
0.  `Success address` (hex): destination address for sending the all locked coins if `Value` matches with voting result. Parameter is not mandatory. 
0.  `Fail address` (hex): destination address for sending the all locked coins if `Value` does not match with voting result. Parameter is not mandatory. 

Example:
```
{
  "method": "contract_estimateDeploy",
  "params": [
    {
      "from": "<Address>",
      "codeHash": "0x03",
      "amount": 1240,
      "maxFee": 123,
      "args": [
        {
          "index": 0,
          "format": "hex",
          "value": "<OracleVoting smart contract address>"
        },
        {
          "index": 1,
          "format": "byte",
          "value": "0"
        },
        {
          "index": 2,
          "format": "hex",
          "value": "<Address>"
        },
        {
          "index": 3,
          "format": "hex",
          "value": "<Address>"
        }
      ]
    }
  ],
  "id": 1,
  "key": "<api key>"
}
```
### `deposit` method

See static parameters for the `call` methods [here](https://github.com/idena-network/idena-desktop/wiki/Idena-smart-contracts#contract_call-and-contract_estimatecall-methods). 



Example:
```
{
  "method": "contract_estimateCall",
  "params": [
    {
      "from": "<Address>",
      "contract": "<Address>",
      "method": "push",
      "amount": 1240,
      "maxFee": 123,
      "broadcastBlock": 0
    }
  ],
  "id": 1,
  "key": "<API key>"
}
```

### `push` method
```
...
```

### `refund` method
```
...
```

### `terminate` method
```
...
```



