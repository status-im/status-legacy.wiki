https://github.com/ConsenSys/eth-lightwallet

**We all need to read and understand HD key generation as well**

 https://en.bitcoin.it/wiki/Deterministic_wallet 

 https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki

https://bitcoinmagazine.com/articles/deterministic-wallets-advantages-flaw-1385450276

There is an implementation using eth-lightwallet.js at 

http://lightwallet.surge.sh

```
if you create a new wallet, you will see the flow is very similar to what we have on onboarding
entropy -> generate passphrase (and ask user to write it down) -> encrypt with with password
then you can restore from pass phrase as well
```