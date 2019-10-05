## Creating a SocketCluster Client instance is as simple as calling Create

![Screenshot](https://i.ibb.co/HHSR9QD/socketcluster-create.png)

_*Note : Keep in mind that the create function as to be able to access the game world to be able to work,_

## Advanced Settings, Click the little arrow down for more advanced options.

![Screenshot](https://i.ibb.co/mtzDVLR/socketcluster-create-advanced.png)

_*Note : If you are using the next generation aSyngular change the protocol version to ASyngular and the path to /asyngular/,_

## Reference to SocketCluster Client instance
make sure that after creating the SocketCluster Client instance you save the instance to a variable in Blueprint other wise it will be garbage collected after a couple minutes since the engine does not know if this instance is still being used or not.

_*Note : The variable type is SCClientSocket,_

![Screenshot](https://i.ibb.co/ZKWNgDG/socketcluster-create-reference.png)
