# Prerequisites
* Launch Ubuntu 16.04 LTS
* Clone the ComplianceBlock repository with commands: 
* * `cd ~`
* * `git clone https://github.com/VerimatrixGen1/DemoBlockchain.git`

# Geth Installation
* `sudo apt-get install software-properties-common`
* `sudo add-apt-repository -y ppa:ethereum/ethereum`
* `sudo apt-get update`
* `sudo apt-get install ethereum`
* Configure Firewall (if not already done) 
* * Enable TCP port 30303
* * Enable UDP port 30301

# Geth Configuration
* `cd ~/DemoBlockchain`
* Load Genesis Block
* * `./InitGeth.sh`
* Create Account
* * `geth account new -datadir "./GethData"` 
* Start Miner
* * Open new terminal
* * `cd ~/DemoBlockchain`
* * `./StartMiner.sh`
* * After several seconds "Commit new mining work" should appear
* From original terminal verify the miner is running
* * `ps -ef` should have an entry starting with _geth --mine ..._
* Connect to miner from original terminal
* * `./AttachGeth.sh`
* * `admin.peers`
* * * There should be at least one peer in the network
* * `exit`

