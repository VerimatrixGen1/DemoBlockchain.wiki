# Prerequisites
* Clone ComplainceBlock Repo
* Install Geth
* Install Solc
* Modify Alias.js to include the account number for the contract owner
* * var ContractOwner = eth.accounts[** TBD **]
* Start a miner

# Compile Contract
* `cd ~/Demo/SimpleStorage`
* `./Compile.sh`
* * Verify SimpleStorage.js was created

# Launch and Test Contract
* `cd ~/DemoBlockchain`
* `./AttachGeth.sh`
* `loadScript("Alias.js")`
* `personal.unlockAccount(ContractOwner)`
* Enter passphrase
* `loadScript("./SimpleStorage/LaunchSimpleStorage.js")`
* Wait for transaction, which may take up to 40 seconds
* Modify Alias.js to save SimpleStorageAddress
* * var SimpleStorageAddress = "0x*****"
* `SimpleStorage.get()`
* * result should be 0
* `SimpleStorage.set(1,{from:ContractOwner,gas:470000})`
* `eth.pendingTransactions`
* * Wait until pending transaction list is empty
* `SimpleStorage.get()`
* * result should be 1

# Load and Test Contract
* DO NOT FORGET: Modify Alias.js such that SimpleStorageAddress is up to date
* `cd ~/ComplianceBlock`
* `./AttachGeth.sh`
* `loadScript("Alias.js")`
* `personal.unlockAccount(ContractOwner)`
* Enter passphrase
* loadScript("./SimpleStorage/LoadSimpleStorage.js")
* SimpleStorage.get()
* * result should be 1 (Set to 1 in testing after contract launch)
* `SimpleStorage.set(2,{from:ContractOwner,gas:470000})`
* `eth.pendingTransactions`
* * Wait until pending transaction list is empty
* `SimpleStorage.get()`
* * Result should be 2




