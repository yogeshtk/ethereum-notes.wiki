

**Creating the geneis**

````geth --fast --identity "yogeshs_node" --bootnodes enode://2aa5fc4265907e9c08bd2e5e8b2108124afa4e70f7ff817254c5ae01b8ae314548528ac940dd21bc0d2270ec61a197963f84230f7dfa2f1e170281f19113f263@86.4.117.141:30304,enode://10f80c4a93aa576bf0fbcb103291a5398b91dd7fadcc9919fb1133ba94b16a973c5dc1e6267d91d802bb3f3d9b14a21c13b9030b6b7f1f7ddd0158e65d05a125@86.4.117.141:30303 --cache 512 --ipcpath ~/Library/Ethereum/geth.ipc --networkid 987654321 --datadir ~/.ethereum_private  console ````

**creating Peer1**


````geth --fast --identity "yogeshs_node_peer1" --port 30304 --cache 512 --ipcpath ~/Library/Ethereum/geth_peer1.ipc --networkid 987654321 --datadir ~/.ethereum_private_peer1  console ````

Creating an account

````> personal.newAccount("yogesh")

    "0x392a4094d3751edb7a210d4ba41df483a55aaff0" ````


Listing accounts

````> web3.eth.accounts

    ["0x392a4094d3751edb7a210d4ba41df483a55aaff0"]````


get node info

```` > admin.nodeInfo
{
  enode: "enode://10f80c4a93aa576bf0fbcb103291a5398b91dd7fadcc9919fb1133ba94b16a973c5dc1e6267d91d802bb3f3d9b14a21c13b9030b6b7f1f7ddd0158e65d05a125@0.0.0.0:30303",
  id: "10f80c4a93aa576bf0fbcb103291a5398b91dd7fadcc9919fb1133ba94b16a973c5dc1e6267d91d802bb3f3d9b14a21c13b9030b6b7f1f7ddd0158e65d05a125",
  ip: "0.0.0.0",
  listenAddr: "[::]:30303",
  name: "Geth/v1.4.9-stable/windows/go1.6.2",
  ports: {
    discovery: 30303,
    listener: 30303
  },
  protocols: {
    eth: {
      difficulty: 17179869184,
      genesis: "0xd4e56740f876aef8c010b86a40d5f56745a118d0906a34e69aec8c0db1cb8fa3",
      head: "0xd4e56740f876aef8c010b86a40d5f56745a118d0906a34e69aec8c0db1cb8fa3",
      network: 987654321
    }
  }
}
> ````


creating peer1
--peer1
````geth --fast --identity "yogeshs_node_peer1" --port 30304 --cache 512 --ipcpath ~/Library/Ethereum/geth_peer1.ipc --networkid 987654321 --datadir ~/.ethereum_private_peer1  console````

attach to a node
````>geth attach ipc:\\.\pipe\C:\Users\yogesh/Library/Ethereum/geth.ipc ````
````
