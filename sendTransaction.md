The **sendTransaction** method allows you to send transaction to one or several addresses. Also, it allows you to use a payment_id for a transaction to a single address. If sending from a single address, then the change address is not required.

Example: Multiple transfers in a single transaction
```javascript
{  
   "params":{  
      "anonymity":4,
      "fee":1000,
      "unlockTime":0,
      "addresses":[ 
         "ccx7ZR5167Z9AburnDZ3Wu8712yejVd78TCFZKWn1gTidA1hJfwsVWUYLaAhRjv4qwMBzwGakB6VeGWfV9ZZvkAu8j2ehPA3Sv"
      ],
      "transfers":[ 
         {  
            "amount":20000000,
            "address":"ccx7BtV8DUGNZHxW3k9o2kSzAbwSm33sFMRiR1FRDy2wNuWh5bkFvKeYLaAhRjv4qwMBzwGakB6VeGWfV9ZZvkAu8j2ej6aF7R"
         },        
         {  
            "amount":20000000,
            "address":"ccx7V4GWENfe7A38kWpj9EHJ1qHpaztsNNX8x44Kgo6dHKbDwkM6DMnYLaAhRjv4qwMBzwGakB6VeGWfV9ZZvkAu8j2edna4U6"
         },           
         {  
            "amount":20000000,
            "address":"ccx7eDWHZTgTZy7gbNL3vPgMiv9CZ1ckaCEQRiBkQmXVGQxAXVXVPunYLaAhRjv4qwMBzwGakB6VeGWfV9ZZvkAu8j2eg6ijCG"
         }
      ],
      "changeAddress":"ccx7ZR5167Z9AburnDZ3Wu8712yejVd78TCFZKWn1gTidA1hJfwsVWUYLaAhRjv4qwMBzwGakB6VeGWfV9ZZvkAu8j2ehPA3Sv"
   },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"sendTransaction"
 }
```

Return value example:
```javascript
 {  
   "jsonrpc":"2.0",
   "id":"test",
   "result":{  
      "transactionHash":"93faedc8b8a80a084a02dfeffd163934746c2163f23a1b6022b32423ec9ae08f"
   }
 }
```