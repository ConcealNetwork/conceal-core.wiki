The **getBlockHashes** method returns an array of block hashes for a specified block range.

Input example:
```
 {  
   "params":{  
      "blockCount":5,
      "firstBlockIndex":0
   },
   "jsonrpc":"2.0",
   "id":"test",
   "method":"getBlockHashes"
 }
```
Output example:
```
 {  
   "jsonrpc":"2.0",
   "id":"test",
   "result":{  
      "blockHashes":[ 
         "8a6f1cb7ed7a9db4751d7b283a0482baff20567173dbfae136c9bceb188e51c4",
         "657cd1c33df7f4250d581c97db665cb4a1856ebfadd6efabaeab745c2c76b1be",
         "21047174f74576b6722e72646d7bd553e17d7c9f07fef05151bb1f9df7ed9dd8",
         "504b9bfb2cd34531551cb2d68ea3e34e030d991164589ba7ed24e16fed3ea374",
         "d9d36b5226d11b2cf60e3cf2038b21032c4ac753eabc32fbdd506158f95a69ca"
      ]
   }
 }
```