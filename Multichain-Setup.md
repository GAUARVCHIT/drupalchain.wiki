## Create and launch a MultiChain Blockchain
If you do not yet have a chain to work with, [Download MultiChain](https://www.multichain.com/download-install/) to install MultiChain and create a chain named _chain1_ as follows:

`multichain-util create chain1`

`multichaind chain1 -daemon`

If you want to stop the server then run command:

`multichain-cli chain1 stop`

Note:- 
1. To run above commands, navigate to folder of downloaded Multichain files in command line.
2. After chain starts to run, it will provide you the path of `**_params.dat_**` and `**_multichain.conf_**` file on command line. These files contains secret configuration of this Multichain.

For more information visit [multichain-web-demo](https://github.com/MultiChain/multichain-web-demo)
