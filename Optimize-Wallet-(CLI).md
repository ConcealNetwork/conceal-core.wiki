In the CLI wallet there are three commands that help you optimize your wallet:

### outputs

This command shows you the total number of outputs in your wallet. The more outputs in your wallet, the more
optimization your wallet will need to send large transactions. If you have less than 100 outputs, then you do not need
to optimize your wallet.

```shell
[wallet ccx7Pz]: outputs
233
```

### optimize

When you run this command, it runs a single optimization round, usually reducing the number of outputs by a 100. You can
do this over and over again until you can the desired amount.

```shell
[wallet ccx7Pz]: optimize
Money successfully sent, transaction 
c273bb88f7957c3bc25f79ff2494a30ffa226d3a06c95f3ba49eb4b6dc334e97
Transaction secret key 
02464c66f23f077e9bd859e5aec87d2b8802f4f6871e860ee212398e8782cf0d
```

Then you will see that the number of outputs has reduced:

```shell
[wallet ccx7Pz]: outputs
136
```

### optimize_all

When you have thousands of outputs or want to send one large transaction, that involves all or almost all of the funds
in your wallet, then you can run this command. The command runs several optimization rounds at once. You will see the
number of outputs and the number of optimization rounds that the process will run. Some wallets, with several thousand
outputs, will need several rounds of **optimize_all**. It depends on how much you want to send and how many outputs you
have.

```shell
[wallet ccx7Pz]: optimize_all
Total outputs: 396
Total optimization rounds: 3
```

**Always use the latest version of conceal-wallet**

---
> **Note:** Binary names `conceald`, `concealwallet`, `walletd`, and `optimizer` are legacy naming used before Conceal Core version **6.7.6**. From **6.7.6** onward use `conceal-daemon`, `conceal-wallet`, `conceal-walletd`, and `conceal-optimizer`.
