# Play Wallet API
Niko Technologies Play Wallet API docs

## To Start Integration
To start integration, you should receive a key pair `PUBLIC_KEY` and `SECRET_KEY` from the integration manager.
Also, you should provide a URL where you will receive webhooks. It can be changed by the integration manager.

## Environments

**Staging:** https://open-api-pay-stage.elegro.eu

**Production:** https://open-api-pay.elegro.eu

## Table of Contents

* [Authorization](Authorization)

* [Card](Card)  
  * [Top up card](Card#top-up-card)

* [Transactions](Transactions)  
  * [Get main account transactions](Transactions#get-main-account-operations)
  * [Get main account balance](Transactions#get-main-account-balance)

* [User](User)
  * [Get users list](User#get-users-list)
  * [Get user active cards](User#get-user-active-cards)
  * [Create user](User#create-user)