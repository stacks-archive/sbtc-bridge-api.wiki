# Purpose

The purpose of the Bridge API is to collect information from various blockchain sources, aggregate it into a local no sql data base and make it available to the sBTC Bridge Client application - and other applications that may find a use for this data.

The data relates to user initiated sBTC operations;

* Wrap BTC
* Unwrap sBTC

In addition there are secondary bitcoin and stacks transactions that are initiated in response to these by signers (stackers acting as signers in the context of an sBTC decentralised stacking pool). For example the wrap transaction, (also known as a `commit`), is paired by a transaction initiated within the stacks node known as the `reveal` transaction. That is the Stacks node spends the output sent by the user in order prompt the Clarity layer into minting the sBTC to the end user.

It is these transactions that the API keeps track of using data polled from the Bitcoin and Stacks blockchains and also from reading the contract event log of the sBTC contracts.


