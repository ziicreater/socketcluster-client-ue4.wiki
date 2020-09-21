## API - SocketCluster AuthEngine

The default authentication mechanism in SocketCluster is JWT.

Using the SCAuthEngine you can decide what SocketCluster should do with the AuthToken.

The default AuthEngine ([SCDefaultAuthEngine](https://github.com/ziicreater/socketcluster-client-ue4/blob/master/SocketCluster/Source/SCAuthEngine/Private/SCDefaultAuthEngine.cpp)) loads the AuthToken in memory and will be destroyed when you close the game.

Creating your own AuthEngine is very simple.

## Creating An Custom AuthEngine.

### Step 1:
Adding the AuthEngine Module to your Project.Build.cs file.

Add **SCAuthEngine** to PublicDependencyModuleNames
``` cpp
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "SCAuthEngine" });
```

### Step 2:
Create a New C++ class based on UObject.

### Step 3:

Include the SCAuthEngine Interface 
``` cpp
#include "SCAuthEngine.h"
```

Change the derived class to USCAuthEngine.

Before:
``` cpp
class YOURPROJECTNAME_API YOURCLASSNAME : public UObject
```

After:
``` cpp
class YOURPROJECTNAME_API YOURCLASSNAME : public USCAuthEngine
```
### Step 4:
Implement the virtual functions below and create your custom AuthEngine.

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