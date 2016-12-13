The **Sandbox** provides a Solidity Smart Contract compiler, Solidity IDE and REPL. It allows you to develop Smart Contracts from within Cakeshop, deploy them to your blockchain network and interact with them.

[[https://github.com/jpmorganchase/cakeshop-docs/blob/master/images/sandbox-main.png]]

##Contract Editor
As expected, the editor is where you write your Solidity Contracts.  You can create new .sol files and view .sol files that are stored in the Cakeshop contract library.

> NOTE: Solidity contracts are currently saved in the browser's local cache.  It is not guaranteed that they will be accessible if you upgrade to a new version of Cakeshop or clear out your browser cache.  You should continue to use standard version management software for your contracts and use Cakeshop primarily as a rapid development environment.


####Functionality Spotlight
* When switching between contract files, the 'Or Deploy From Editor' dropdown will be updated to the contract file that is currently in focus.  Wait until the refresh icon (circular arrows) disappears before selecting your contract from the dropdown.  The dropdown will be populated with all of the contracts defined in the given contract file.
* Clearing the Paper Tape within the Sandbox will only clear the local history from the UI – nothing will be cleared from the underlying blockchain

##Contract Manager
[[https://github.com/jpmorganchase/cakeshop-docs/blob/master/images/sandbox-menu.png]]

###Transactions Panel

<em>The Transactions Panel allows you to deploy your contract files to your network, make calls to contracts and send Transactions to contracts.</em>

[[https://github.com/jpmorganchase/cakeshop-docs/blob/master/images/sandbox-transaction-panel.png]]

#### Deploying Contracts

To deploy a contract to the network, select the relevant file in the editor and then select the relevant contract within that file from the 'Deploy from Editor' widget. 

The constructor params will be available to populate.

**private for**: When running Cakeshop on Quorum, you can make Transactions and contracts private by providing the list of (constellation) public keys that you want the Transaction/contract to be private to. 

> Note: when switching between file tabs, there may be a delay before the file's contracts are available in the 'Deploy from Editor' drop down.

[[https://github.com/jpmorganchase/cakeshop-docs/blob/master/images/sandbox-deploy2.png]]

#### Transacting with Contracts
To send a Transaction to a contract, first choose the contract you are interested in.  You can either:
* Select from the list of deployed contracts
* Provide the address

[[https://github.com/jpmorganchase/cakeshop-docs/blob/master/images/sandbox-choose.png]]

Once selected, the Contract's methods will be displayed, indicating whether they can be called or transacted with.
* **From Address**: choose the Ethereum account to make the call/send the Transaction from
* **Private For**: For Quorum nodes, specify the constellation public key(s) of the counterparties you would like the Transaction to be private for.

[[https://github.com/jpmorganchase/cakeshop-docs/blob/master/images/sanbox-transact.png]]



####Functionality Spotlight
* Clearing the Paper Tape within the Sandbox will only clear the local history from the UI – nothing will be cleared from the underlying blockchain