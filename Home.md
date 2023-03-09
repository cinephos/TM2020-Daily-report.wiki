# Welcome to the TM2020 Daily report wiki!

The cs project file `.csproj` is not included. If you are using [VS code](https://code.visualstudio.com/), it can be created by following this procedure:

From a terminal, jump to the project's directory and run the following commands:

`dotnet new console --language C#`

`dotnet add package GBX.NET`

`dotnet add package GBX.NET.LZO`

`dotnet add package SMBLibrary`


**Next step:** You need to edit `Definitions.cs` file which contains all configuration variables. 

In order to reach **CHECKPOINT 1** on your local gaming PC, go the project's directory and run the following terminal command:

`dotnet run`

In order to reach **CHECKPOINT 1** from a different computer via smb, go to the project's directory run the following terminal command:

`dotnet run remote`

_Note: My Autosaves directory contains 1.5Gb data in 1200 files. Processed locally, it takes 8 seconds. Processed from a different computer via WiFi, it takes 3 minutes._


