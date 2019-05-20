* Created separate contracts that inherit functionality, but allows for bypassing the security measures specifically the hashes signed through metamask for each transaction. 
* This works by using the internal subfunction for the transaction directly, which has been decoupled from the security checks. 

## Seeding the projects
In the migrations contract we import a seeding function from seed.js, that takes instances of the contract and calls their functionality to populate the blockchain with fake project data as well as a number of fake token purchase and vote transactions. To demonstrate functionality, one of the pitched projects will activate after this seeding process. This happens automatically because one of the projects will have reached their capital requirement while being the project with the most votes. 

