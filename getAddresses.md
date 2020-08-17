The **getAddresses** method returns an array of address from the current container.

### Request Format:

JSON-RPC
```javascript
 {  
   "params":{  
   },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"getAddresses"
 }
```

### Response Format:

JSON-RPC
```javascript
 {  
   "jsonrpc":"2.0",
   "id":"test",
   "result":{  
      "addresses":[ 
         "ccx7T5VmdqmA7bWqSH37p87hSXBdTpTogN4mGHPARUSJaLse6jbXaVbVkLs3DwcmuD88xfu835Zvh6qBPCUXw6CHK8koDCt",
         "ccx7T5VmdqmA7bWqSH37p87hSXBdTpTogN4mGHPARUSJaLse6jbXaVbVkLs3DwcmuD88xfu835Zvh6qBPCUXw6CHK8koDCt"
      ]
   }
 }
```

Response Details:

| Argument       | Description       | Format |
| -------------- | ----------------- | ------ |
| **addresses** | Array of wallet addresses | array of strings |