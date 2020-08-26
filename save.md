The **save()** method allows you to save your wallet.

### Request Format

JSON-RPC
```javascript
 {  
   "params":{  
   },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"save"
 }
```
 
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