The **reset** method allows you to re-sync (rescan) your wallet container including all of the containers addresses. Please note that on containers with a lot of wallets and transactions, the process can take some time. The more addresses and transactions, the longer it can take and the more resources intensive it can be. With the **getStatus** command, you can see the current status of the resync.

**Important:** If the view_secret_key is not given, it resets the wallet and re-syncs it. If the view_secret_key argument is given then the  method substitutes the existing wallet with a new one with a specified view_secret_key and creates an address for it. 


### Request Format:

JSON-RPC
```javascript
 {  
   "params":{  
      "viewSecretKey":"4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907"
   },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"reset"
 }
```


Request details:

| Argument   | Mandatory | Description                                                                                      | Format |
| ---------- | --------- | ------------------------------------------------------------------------------------------------ | ------ |
| **scanHeight** | No        | The height to begin scanning for transactions at. This can greatly speed up wallet syncing time. | int    |


### Response Format:

JSON-RPC

```javascript
 {  
   "jsonrpc":"2.0",
   "id":"test",
   "result":{  
   }
 }
```

### Possible Errors:
- _Parse error_ - Incorrect formatting, JSON, or quotation marks used.