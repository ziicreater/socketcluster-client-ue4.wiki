## Creating An Custom CodecEngine.

### Step 1:
Adding the CodecEngine Module to your Project.Build.cs file.

Add **SCCodecEngine** & **SCJson** to PublicDependencyModuleNames
``` cpp
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "SCCodecEngine", "SCJson" });
```

### Step 2:
Create a New C++ class based on UObject.

### Step 3:

Include the SCCodecEngine Interface & JsonConvert Header
``` cpp
#include "SCCodecEngine.h"
#include "SCJsonConvert.h"
```

Change the derived class to USCCodecEngine.

Before:
``` cpp
class YOURPROJECTNAME_API UYOURCLASSNAME : public UObject
```

After:
``` cpp
class YOURPROJECTNAME_API UYOURCLASSNAME : public USCCodecEngine
```
### Step 4:
Implement the following virtual functions:

_**YOURCLASSNAME.h**_
``` cpp
virtual FString Encode(TSharedPtr<FJsonValue> Data) override;

virtual TSharedPtr<FJsonValue> Decode(FString Data) override;
```

_**YOURCLASSNAME.cpp**_
``` cpp
FString UYOURCLASSNAME::Encode(TSharedPtr<FJsonValue> Data)
{
	// Write your Encode code
}

TSharedPtr<FJsonValue> UYOURCLASSNAME::Decode(FString Data)
{
	// Write your Decode code
}
```

**Note:** Make sure that the server understands the incoming data and can decode it to a Json Object you can find the default SCFormatter [Here](https://github.com/SocketCluster/sc-formatter/blob/master/index.js)