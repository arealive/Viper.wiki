For security purposes, three independent full-node wallet implementations were originally created for Ethereum. 

1. [Geth](Geth)
2. [Eth](Eth)
3. [Pyethapp](Pyethapp) leverages [pyethereum](PyEthereum) and [pydevp2p](Pydevp2p)

The clients have almost identical functionality, so the one you pick is left to personal choice on platform, language and what your planned use is for the network.

If you are building a business that needs to have maximum uptime guarantees to the Ethereum network, we recommend that you run at least one instance of both clients to ensure reliability.<sup>1</sup>

More clients were built including:

- [Parity](Parity) a full-node wallet and dapp browser that integrates into a web browser.
- [testrpc](Testrpc) a developer friendly client<sup>2</sup>
***
[1] [https://ethereum.org/cli](https://ethereum.org/cli)

[2] <https://blog.zeppelin.solutions/the-hitchhikers-guide-to-smart-contracts-in-ethereum-848f08001f05>