The **getDeposit** method shows the details of a deposit given the depositId.

### Request Format:

JSON-RPC
```javascript
{  
    "params":{  
      "depositId": 2
    },
    "method":"getDeposit"
 }
```
 
Request Details:

| Argument       | Mandatory | Description                                                | Format  | 
|----------------|-----------|------------------------------------------------------------|---------|
| **depositId** | Yes        | The depositId              | int  |

### Response Format:

JSON-RPC
```javascript
{
    "jsonrpc": "2.0",
    "result": {
        "address": "ccx7Xh4S7w3RtRbmfv......................5hw2eXjGwyiC8JfT3vPaUSmg9g1utGShBrGS",
        "amount": 1000000,
        "creatingTransactionHash": "495f5944490c0ae76eee4c5634a1f9374d7406e728d45fabc4972f997c5e115d",
        "height": 488775,
        "interest": 2416,
        "locked": false,
        "spendingTransactionHash": "",
        "term": 21900,
        "unlockHeight": 510675
    }
}
```

Response Details:
| Argument       |Description                                                | Format  | 
|----------------|------------------------------------------------------------|---------|
| **address** | Address of the deposit holder                                 | string  |
| **amount** | The amount deposited                                 | int  |
| **creatingTransactionHash** | Hash of the creating transaction                                 | string  |
| **height** | The height the deposit was locked                                 | int  |
| **interest** | Interest generated at maturity                                 | int  |
| **locked** | Current status of the deposit                                 | bool  |
| **spendingTransactionHash** | Hash of the spending transaction                                 | string  |
| **term** | The length of the deposit                                 | int  |
| **unlockHeight** | The height when the deposit unlocks                                | int  |


### Possible Errors:
- _Object not found_ - The wallet address does not exist in this container.
- _Invalid address_ - The source address is not a valid Conceal wallet address.
- _Parse error_ - Incorrect formatting, JSON, or quotation marks used.
- _Internal error occurred_ - Deposit does not exist or depositId incorrect.