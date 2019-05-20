Migrating 
truffle migrate --compile-all --reset --network ropsten

For seeding 
truffle exec '/seed/step1.js'--network ropsten
truffle exec '/seed/step2.js'--network seedInvestor1
truffle exec '/seed/step3.js'--network seedInvestor2
truffle exec '/seed/step4.js'--network ropsten

(path to truffle folder from root)

files are structured into separate steps under the seed folder: 
step1 - deploying projects as developer 
step2 - buying and voting from investor 1
step3 - buying and voting from investor 2
step4 - deploying cashflows as developer 

