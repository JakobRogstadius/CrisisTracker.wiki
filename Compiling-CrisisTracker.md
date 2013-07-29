# Compiling the CrisisTracker back-end

First install the Mono framework (Linux/Mac/Windows), or .Net framework (Windows). CrisisTracker has been tested with Mono 2.10.9.

Compile the CrisisTracker back-end using the following commands from the `/Server` directory:
```
> mcs -r:MySql.Data.dll,LinqToTwitterCP.dll -pkg:dotnet -target:library -out:CrisisTracker.Common.dll Common/*.cs
> mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:SampleStreamConsumer.exe SampleStreamConsumer/*.cs
> mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:FilterStreamConsumerAidr.exe FilterStreamConsumerAidr/*.cs
> mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:AidrRedisConsumer.exe AidrRedisConsumer/*.cs
> mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:TweetParser.exe TweetParser/*.cs
> mcs -r:MySql.Data.dll,LinqToTwitterCP.dll,CrisisTracker.Common.dll -pkg:dotnet -out:TweetClusterer.exe TweetClusterer/*.cs
```

You should now have the following files in the `/Server` directory.
- CrisisTracker.Common.dll
- FilterStreamConsumer.exe
- SampleStreamConsumer.exe
- TweetParser.exe
- TweetClusterer.exe
- settings.xml (if this is missing, copy it from `/Server/Common`)

To run the system, place the files in `/bin/ct` and run the shell scripts in `/bin`.