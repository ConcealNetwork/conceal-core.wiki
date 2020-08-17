The **deleteAddress** method deletes a specified wallet address from the container.

### Request Format:

JSON-RPC
```javascript
{
   "params": {
      "address": "ccx7L59nUL2jWiyGwf......B6VeGWfV9ZZvkAu8j2efKjZzA"
   },
   "jsonrpc": "2.0",
   "id": "test",
   "method": "deleteAddress"
}
```
 
Request Details:

| Argument       | Mandatory | Description                                                                                                            | Format  | 
|----------------|-----------|------------------------------------------------------------------------------------------------------------------------|---------|
| **address** | Yes        | Address of a wallet that is a part of this container                                  | string  |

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
- _Object not found_ - The wallet address does not exist in this container.
- _Invalid address_ - The input address is not a valid Conceal wallet address.
- _Parse error_ - Incorrect formatting, JSON, or quotation marks used.