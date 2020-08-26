The Conceal RPC Wallet (walletd) is an HTTP server which provides a JSON 2.0 RPC interface for integration of payment operations and address management.

### **Download**
 
To start the integration process you should first download the latest Conceal RPC Wallet for your operating system. 
You can get the latest version on our [releases page](https://github.com/concealnetwork/conceal-core/releases). Current operating support is limited to Windows x64, Ubuntu 16.04, Ubuntu 18.04 LTS, Ubuntu 20.04, ARM, ARM64, and macOS. Alternatively, you may also build RPC Wallet from the [source code](https://github.com/concealnetwork/conceal-core).

### Getting Started

For instructions on getting started with your RPC wallet please follow [this guide](Getting-Started). It covers [creating a new wallet container](https://github.com/ConcealNetwork/conceal-core/wiki/Getting-Started#generate-a-new-wallet-container).


| **General Methods** 
    -  [reset](reset)
    -  [save](save)
    -  [getStatus](getStatus)
    -  [getBalance](getBalance) |
| **Private Key Methods**
    -  [getViewKey](getViewKey)
    -  [getSpendKeys](getSpendKeys) |
-  **Wallet Address Methods**
    -  [getAddresses](getAddresses)
    -  [createAddress](createAddress)
    -  [deleteAddress](deleteAddress)
-  **Deposit Methods**
    -  [createDeposit](createDeposit)
    -  [getDeposit](getDeposit)
-  **Transaction Methods**
    -  [getTransaction](getTransaction)
    -  [getTransactions](getTransactions)
    -  [getTransactionHashes](getTransactionHashes)
    -  [getUnconfirmedTransactionHashes](getUnconfirmedTransactionHashes)
    -  [sendTransaction](sendTransaction)
    -  [estimateFusion](estimateFusion)
    -  [sendFusionTransaction](sendFusionTransaction)

