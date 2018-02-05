# Welcome to the DemoBlockchain wiki!

The following instructions describe the steps required to start a private Ethereum blockchain, install the tools needed to build and interact with smart contracts, and how to build a simple contract.

The Compliance blockchain uses device supplied information to retrieve compliance records, or company asserted data.  The ModelId is the common identifier connecting all compliance and assertion contracts together.   The ModelInfo contract provides the means to guarantee global uniqueness.

The following diagram shows multiple compliance contracts, along with manufacturer assertions, and how each of the data fields connect together.  For tables in which the output loops back to the same table, this represents a data row, which can reference another data row in the same table.

[[https://github.com/VerimatrixGen1/DemoBlockchain/blob/master/Wiki/Images/AWS%20Lightsail%20Create2.png]]




## Steps
* Launch a cloud computer (Recommend either AWS or Google, but any Ubuntu LTS image should work)
* * [[Launch AWS Lightsail Instance]]
* * [[Launch Google Cloud Compute]]
* [[Launch a private Ethereum blockchain and Geth Installation]]
* [[Install Solidity Compiler]]
* [[Build and deploy a simple contract]]


