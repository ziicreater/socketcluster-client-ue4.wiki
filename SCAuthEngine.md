## API - SCAuthEngine

The default authentication mechanism in SocketCluster is JWT.

Using the SCAuthEngine you can decide what SocketCluster should do with the AuthToken.

The default AuthEngine ([SCDefaultAuthEngine](https://github.com/ziicreater/socketcluster-client-ue4/blob/master/SocketCluster/Source/SCAuthEngine/Private/SCDefaultAuthEngine.cpp)) loads the AuthToken in memory and will be destroyed when you close the game.

## Saving The AuthToken.
``` cpp
/**
* Save Authentication Token.
*
* @param Name		Authentication Token Name
* @param Token		Authentication Token Value
* 
* @return		Returns Token that has been saved.
*/

virtual FString SaveToken(FString Name, FString Token) override;
```

## Removing The AuthToken.
``` cpp
/**
* Remove Authentication Token.
*
* @param Name		Authentication Token Name
*
* @return		Returns Token that has been removed.
*/

virtual FString RemoveToken(FString Name) override;
```

## Loading The AuthToken.
``` cpp
/**
* Load Authentication Token.
*
* @param Name		Authentication Token Name
*
* @return		Returns Token.
*/

virtual FString LoadToken(FString Name) override;
```