# Introduction

This library is meant for js developers who needs to query the DPoS blockchain public informations through APIs. 

**Table of contents**

* [Callbacks vs promises](#callbacks-vs-promises)
* [Error handling](#error-handling)
* [TypeScript Support](#typescript-support)
* [Examples](#examples)
  * [Account Queries](#accounts-module)
  * [Block Queries](#blocks)
  * [Transaction Queries](#transactions)
* [The Transport API](#transport-api)


## Callbacks vs Promises

The library supports *both* callbacks and promises. Every method has the **option** to pass a `callback` function as last parameter. You can decide which coding style you prefer.

## Error Handling

Wether you use callbacks or promises an error can occur while querying the blockchain. It could be a network error (such as a Timeout) or an API error (ex: account not found). In any case, the error will be wrapped and propagated as an instance of the `Error` class with a meaningful message.

## TypeScript support

The library is entirely written in *TypeScript* hence you'll directly or indirectly benefit from this when coding on an IDE which supports TypeScript definition files to code assist you.

# Examples

Here is a **non exhaustive** set of examples.

## Accounts module

Access the accounts module by calling `.accounts`. All the methods and are described [here](https://vekexasia.github.io/dpos-api-wrapper/interfaces/accountsapi.html).

### Example: Get account information by address

```javascript
dposAPI.accounts.getAccount(myAddress)
  .then((accountData) => console.log(accountData));
```

Or in callback style:

```javascript
dposAPI.accounts.getAccount(myAddress, (err, accountData) => {
  if (!err) {
    console.log(accountData);
  }    
});
```

In case of success the returning data will look like

```json
{
  "success": true,
  "account": {
    "address": "9102643396261850794L",
    "unconfirmedBalance": "1582999501649",
    "balance": "1582999501649",
    "publicKey": "2fc8f8048d2573529b7f37037a49724202a28a0fbee8741702bb4d96c09fcbbf",
    "unconfirmedSignature": 1,
    "secondSignature": 1,
    "secondPublicKey": "2b081de7e1433486d956069a6d9aaacfbb5089597ff64cd42249af83143a0ed0",
    "multisignatures": [],
    "u_multisignatures": []
  }
}
```

### Example: Get an account votes

```javascript
dposAPI.accounts.getDelegates(myAddress)
  .then((resp) => console.log(resp.delegates));
```


***

## Blocks 

The blocks submodule is accessible by calling `.blocks`. All the methods and are described [here](https://vekexasia.github.io/dpos-api-wrapper/interfaces/blocksapi.html).

### Example: Get the last 10 blocks

```javascript
dposAPI.blocks.getBlocks({ limit: 10, orderBy: "height:desc" })
  .then((resp) => console.log(resp.blocks));
```

### Example: Get block info from ID

```javascript
dposAPI.blocks.getBlock(blockID)
  .then((resp) => console.log(resp.block));
```

### Example: Get current block height

```javascript
dposAPI.blocks.getHeight()
  .then((resp) => console.log(resp.height));
```

### Example: Get current Forging Reward

```javascript
dposAPI.blocks.getReward(blockID)
  .then((resp) => console.log(resp.reward));
```


***

## Transactions

The transactions submodule is accessible by calling `.transactions`. All the methods and are described [here](https://vekexasia.github.io/dpos-api-wrapper/interfaces/transactionsapi.html).

### Example: Get a specific transaction info by id

```javascript
dposAPI.transactions.get(txID)
  .then((resp) => console.log(resp.transaction));
```

### Example: List transactions by sender Address

```javascript
dposAPI.transactions.getList({senderId: address})
  .then((resp) => console.log(resp.transactions));
```

### Example: List transactions by sender Address and recipient Address

```javascript
dposAPI.transactions.getList({"and:senderId": address, "and:recipientId": recipientAddress})
  .then((resp) => console.log(resp.transactions));
```

***
***
***

# Transport API

The [transport API](https://vekexasia.github.io/dpos-api-wrapper/interfaces/transportapi.html) lets you communicate with a node by broadcasting informations signed client-side. For example if you're looking for a way to broadcast a signed transaction you'll need to use the transport API.

The Transport API needs some setup in order to work as some additional headers needs to be sent over the network so that the nodes can `communicate` with eachother.

This library have 2 methods. One is meant for advanced developers who wants to tune their parameters and another is an utility that covers 99% of the use-cases.

Lets say that you've a signed transaction you want to broadcast to a node all you would need to do is:

```javascript

dposAPI.buildTransport()
  .then((transport) => transport.postTransaction(tx))
  .then((resp) => console.log(resp));
```

This method will, under the hood, build `Transport headers` and call the *more advanced* method [transport](https://vekexasia.github.io/dpos-api-wrapper/interfaces/apiwrapper.html#transport).

This library does not cover offline signing. If you need a way to create and sign offline transaction please take a look at [dpos-offline](https://github.com/vekexasia/dpos-offline)