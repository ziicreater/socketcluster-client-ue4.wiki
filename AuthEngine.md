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
Implement the following virtual functions:

``` cpp
virtual FString SaveToken(FString Name, FString Token) override;

virtual FString RemoveToken(FString Name) override;

virtual FString LoadToken(FString Name) override;
```