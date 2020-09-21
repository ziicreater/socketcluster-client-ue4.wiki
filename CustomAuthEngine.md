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
class YOURPROJECTNAME_API UYOURCLASSNAME : public UObject
```

After:
``` cpp
class YOURPROJECTNAME_API UYOURCLASSNAME : public USCAuthEngine
```
### Step 4:
Implement the following virtual functions:

_**YOURCLASSNAME.h**_
``` cpp
virtual FString SaveToken(FString Name, FString Token) override;

virtual FString RemoveToken(FString Name) override;

virtual FString LoadToken(FString Name) override;
```

_**YOURCLASSNAME.cpp**_
``` cpp
FString UYOURCLASSNAME::SaveToken(FString Name, FString Token)
{
        // Write your saving code.
}


FString UYOURCLASSNAME::RemoveToken(FString Name)
{
        // Write your removing code.
}

FString UYOURCLASSNAME::LoadToken(FString Name)
{
        // Write your loading/retrieving code.
}
```