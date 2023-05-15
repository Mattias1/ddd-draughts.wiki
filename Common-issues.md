## View not found and Access Denied

If you run `sudo ./run-dev.sh` instead of without sudo (which you are supposed to do), then if you build with `dotnet build` it will fail, for some caching problem in `/tmp/SomethingSomethingNuGet`.
You can clear that directory (`sudo rm -rf /tmp/SomethingSomethingNuGet/*`) and it will build just fine ... except if you run it it can't find any cshtml view and crashes.

I don't know how to fix this yet...