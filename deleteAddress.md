The **deleteAddress** method deletes a specified address. 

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
