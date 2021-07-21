****Steps**** to setup DrupalChain Module

__**Step 1:**__ Clone the repository in folder named as _drupalchain_. Please be sure these GitHub files are placed in proper hierarchy 

__**Step 2:**__ Edit `config.txt` file of cloned module with the credentials of your [Multichain](https://github.com/GAUARVCHIT/drupalchain/wiki/Multichain-Setup), which present in `params.dat` and `multichain.conf`.
> default.name=XXXXX

chain name of your block chain. I have setup my chain name as chain1

>default.rpchost=X.X.X.X

It is IP address of host machine. If your blockchain is running on local machine put _127.0.0.1_
and for remote server you can look into _commandline console_ of multichain for this value.

>default.rpcport=XXXX

you can look into _commandline console_ for this value. Usually it is default-rpc-port from _params.dat_ file

>default.rpcuser=XXXXXXXXXXX
>default.rpcpassword=XXXXXXXXXXXXXXXXXXXXXX

username and password for RPC from _multichain.conf_ file. For more info look into [multichain-web-demo](https://github.com/MultiChain/multichain-web-demo)

__**Step 3:**__ Edit 106th and 114th line of [SendAssetController.pnp](https://github.com/GAUARVCHIT/DrupalChain/blob/main/src/Controller/SendAssetController.php) and [SendAssetForm.php](https://github.com/GAUARVCHIT/DrupalChain/blob/main/src/Form/SendAssetForm.php) respectively with path of _config.txt_ inside function 'file_get_contents'.

__**Step 4:**__ Now install the module.
***

Setup is complete. Now navigate to  http://xxxxxxxxxx/chain