* Created separate contracts that inherit functionality, but allows for bypassing the security measures specifically the hashes signed through metamask for each transaction.
* This works by using the internal subfunction for the transaction directly, which has been decoupled from the security checks.

## Seeding Set-up
The truffle.js file allows for aliases for each 'network' and associated settings.
We feed in private keys for three separate wallets. The first is used to instantiate the smart contracts. The other two are used for seeding the data.

The private keys need to be those associated with your metamask profile on deployment. They are housed in the env file, within the truffle folder.


## Seeding the projects
to reset, run
```bash
truffle migrate --compile-all --reset --network ropsten
```
then for each seed
```bash
truffle exec step1 -network seedInvestor1
```
```bash
truffle exec step2 -network seedInvestor2
```
```bash
truffle exec step3 -network seedInvestor1
```
```bash
truffle exec step4 -network seedInvestor1
```
