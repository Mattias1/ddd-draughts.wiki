## View not found and Access Denied

If you run `sudo ./run-dev.sh` instead of without sudo it might use `dotnet build` like commands with root privileges, which means running `dotnet build` will fail because it isn't allowed to access things in `/tmp/NuGetScratch`.
You can fix it by removing the dotnet related temp directories `rm -rf /tmp/MSBuildTemp* && rm -rf /tmp/NuGetScratch/`. After that running `dotnet clean` and `dotnet run` should work again.