**estimateFusion** allows you to check how many inputs you can fuse for a given threshold. Then you can use that information to use **sendFusionTransaction**. Fusion transactions allow you to optimize your wallet(s) when there are too many small outputs to fit in a transactions.

The **threshold** is the value that determines which outputs will be optimized. Only the outputs, lesser than the threshold value, will be included into a fusion transaction. This value is in atomic units, so 1000 is 0.001000 CCX.

The **addresses** field is an array of strings, where each string is an address to check for fuse-able outputs. 
Input example:
```
{  
   "params":{  
      "threshold":1000000,
      "addresses":[  
         "ccx77C9AM1PQataUmbpjmXbZz2KSynxgURYb8moceDPXVWBwt4pjGtvAmfY3qmhcrBZgyKfLGnhGCW8LxBHGiDrrC5GLjhD"
      ]
    },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"estimateFusion"
 }
```

Return value example:
```
 {
   "jsonrpc":"2.0",
   "id":"test",
   "result":{  
      "totalOutputCount":1000,
      "fusionReadyCount":50
   }
 }
```


