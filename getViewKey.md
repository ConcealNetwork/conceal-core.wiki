**getViewKey** method returns your private view key

### Request Format:

Command line
```sh
curl -d '{"jsonrpc":"2.0","id":1,"method":"getViewKey","params":{}}' http://localhost:8070/json_rpc
```

JSON-RPC
```javascript
{
  "method": "getViewKey"
}
```

### Response Details:

| Argument      | Description      | Format |
| ------------- | ---------------- | ------ |
| **viewSecretKey** | Private view key | string |

### Response Format:
```javascript
{
    "jsonrpc": "2.0",
    "result": {
        "privateViewKey": "4aa1520ef8fa169abb500212d1eda02a72b8b2ff37549c09d67d89d3ca90710e"
    }
}
```