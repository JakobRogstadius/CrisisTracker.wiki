First install the Mono framework (Linux/Mac/Windows), or .Net framework (Windows). CrisisTracker has been tested with Mono 2.10.9. It's perfectly fine to compile CrisisTracker on one operating system and running it on another, but the target platform (Mono/.Net) must remain the same between systems.

## Visual Studio

Several project files are included for use with Visual Studio. Using these is recommended if you want to make extensive modifications to the code, however, [integrating Mono as a target platform](http://nbevans.wordpress.com/2013/02/13/targeting-mono-in-visual-studio-2012/) can be a bit tricky. If you are running a Windows deployment, you can change the target platform to .Net in the project settings.

After building, assemblies will be located in the `/Server/[module]/bin/release/` directory.

## Command line 

Compile the CrisisTracker back-end using the following commands from the `/Server` directory:
```
mcs -r:MySql.Data.dll,LinqToTwitterCP.dll -pkg:dotnet -target:library -out:CrisisTracker.Common.dll Common/*.cs
mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:SampleStreamConsumer.exe SampleStreamConsumer/*.cs
mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:FilterStreamConsumerAidr.exe FilterStreamConsumerAidr/*.cs
mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:AidrRedisConsumer.exe AidrRedisConsumer/*.cs
mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:TweetParser.exe TweetParser/*.cs
mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:TweetClusterer.exe TweetClusterer/*.cs
```

You should now have the following files in the `/Server` directory.
- CrisisTracker.Common.dll
- FilterStreamConsumerAidr.exe
- SampleStreamConsumer.exe
- AidrRedisConsumer.exe
- TweetParser.exe
- TweetClusterer.exe
- settings.xml (if this is missing, copy it from `/Server/Common`)

To run the system, place the files in `/bin/ct` and run the shell scripts in `/bin`.