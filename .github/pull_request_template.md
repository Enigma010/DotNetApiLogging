# Definition of Done
The following should be done per change:

- [ ] Open the **DotNetApiLogging.slnx** and run the unit tests validate that all the unit tests work properly.
- [ ] Go to the **DotNetApiLogging.csproj** and update the version. Also go to the **main.yml** file and update the package version:

```
dotnet nuget push "DotNetApiLogging/bin/Release/DotNetApiLogging.1.2.3.nupkg" --api-key $GITHUBCFG_PAT --source "github" --skip-duplicate
```

To be the next appropriate package veriion. Note that in the above example the package version is 1.2.3.
