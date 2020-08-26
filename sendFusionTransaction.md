The **sendFusionTransaction** allows you to send a fusion transaction, by taking funds from selected addresses and transferring them to the destination address. If there aren"t any outputs that can be optimized, **sendFusionTransaction** will return an error. You can use **estimateFusion** to check the outputs, available for the optimization. 

The **threshold** is the value that determines which outputs will be optimized. Only the outputs, lesser than the threshold value, will be included into a fusion transaction. This value is in atomic units, so 1000 is 0.001000 CCX.

The **addresses** field is an array of strings, where each string is an address to take the funds from. If the container or **addresses**  field contains only one address, **destinationAddress** can be left empty and the funds will return to that address.

Input example:
```
{  
   "params":{  
      "anonymity:0,
      "threshold":1000,
      "addresses":[  
         "ccx77C9AM1PQataUmbpjmXbZz2KSynxgURYb8moceDPXVWBwt4pjGtvAmfY3qmhcrBZgyKfLGnhGCW8LxBHGiDrrC5GLjhD"
      ],
      "destinationAddress":"ccx7wr16RtJ5M4wLVM7bnAXSMgimsgxiQtoSTXSBUrsQHQ6CbLKeXwimHyn2iqorN2DqL2b4HcaiJLvPmRbUMVXJTLqbjT"
   },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"sendFusionTransaction"
 }
```

Return value example:
```
 {  
   "jsonrpc":"2.0",
   "id":"test",
   "result":{  
      "transactionHash":"arf23rfeee21312er21243rfeff3dsv34746c2163f23a1b6022b32423ec9ae08f"
   }
 }
```