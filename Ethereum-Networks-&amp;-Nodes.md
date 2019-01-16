# Networks & Ethereum nodes

Networks are Drupal configuration. This module provides a List of networks (ethereum.ethereum_networks.yml). Ethereum nodes and Networks are matched by the Ethereum network ID. Currently there is no UI for editing networks. You can add new network IDs by changing file above and re-enabling the module.

Network Settings are provided at `/admin/config/ethereum/network`.

Ethereum Server also refered as Ethereum Nodes are the connection to the Ethereum Blockchain. We manage the Servers as editable configuration entities.

Default Network setting allows to select a default route Drupal will use to connect to Ethereum Blockchain.

## Using an Ethereum service
Infura You can begin testing with Infura networks provided.

## Running a local/private Ethereum node
Ganache is a very easy to use Ethereum Blockchain for development and testing. It is available for many platforms and has a Block explorer build in.

Docker Ganache-cli has no Block explorer, but it allows you to keep a persisten test chain. Have a look at ganache-cli-docker-compose.

Geth is the go-ethereum client. If you want to use geth (go-ethereum client), install it then start the geth server with rpc. On a Mac this looks like this (be aware that the "*" allows connections from any host):

 geth --testnet  --rpc --rpccorsdomain="*"

Dev# elopment environment with Truffle
If you want to experiment with developing your own smart contract, it is recommended to use Truffle.

Check out the currently provided Login Smart Contract by cloning/forking it. The repository contains a very basic App which helps you understand the registration contract from ethereum_user_connector module.

You can now import SmartContracts from Truffle directly into Drupal configuration.