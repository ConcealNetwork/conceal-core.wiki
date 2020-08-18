The **createDeposit** method creates a new deposit with a source address and a term. The output will return the transactionHash of the creating transaction. The deposit will only reflect in the count and deposit index when the tx is confirmed. This method is available from version 6.3.0 and newer versions only.

### Request Format

JSON-RPC
```javascript
{  
   "params":{  
        "sourceAddress":"ccx7eDWHZTgTZy7gbNL3vP.............zwGakB6VeGWfV9ZZvkAu8j2eg6ijCG",
          "amount": 1000000000,
          "term": 21900
   },
   "method":"createDeposit"
 }
```
 
Request Details:

| Argument       | Mandatory | Description                                                | Format  | 
|----------------|-----------|------------------------------------------------------------|---------|
| **sourceAddress** | Yes        | Wallet address                                  | string  |
| **amount** | Yes        | The amount to deposit                                  | int  |
| **term** | Yes        | The length of the deposit (Minimum 21,900)               | int  |



### Response Format:

JSON-RPC
```javascript
{
    "jsonrpc": "2.0",
    "result": {
        "transactionHash": "0a80b8f3362fe6e79fa057e9bb6815f0d994330399ea7e8adf6e08e65be9be85"
    }
}
```

Response Details:
| Argument       |Description                                                | Format  | 
|----------------|------------------------------------------------------------|---------|
| **transactionHash** | Transaction hash of the creating transaction                                 | string  |

### Possible Errors:
- _Object not found_ - The wallet address does not exist in this container.
- _Invalid address_ - The source address is not a valid Conceal wallet address.
- _Parse error_ - Incorrect formatting, JSON, or quotation marks used.
- _Deposit term is too small_ - The term is less than the minimum 21,900 blocks (one month).
- _Deposit term is too big_ - The term is larger tan the maximum 262,800 blocks (one year).
- _Deposit amount is too small_ - The amount is less than the minimum of 1000000 (1 CCX).
