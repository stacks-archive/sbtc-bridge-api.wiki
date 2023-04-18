## Background

The purpose of the Bridge API is to collect information from the Stacks and Bitcoin blockchain sources, aggregate it into a single data source and make it available to the sBTC Bridge Client application.

The data in question arises from the various transactions that are part of the sBTC protocol;

* Wrap BTC - a bitcoin transaction sent by the user to initiate the process and receive sBTC
* Unwrap sBTC - a bitcoin transaction sent by the user to recover their bitcoin
* Reveal - a bitcoin transaction sent by the stacks node to spend the wrap tx and mint the sBTC

## Why Mongo DB

Mongo is a no sql lightweight, document oriented database, that is a good match for aggregating and linking this type of stateless data.

## Mongo DB in the Bridge

PR 
We have chosen to 





