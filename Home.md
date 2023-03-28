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

_Note: My Autosaves directory contains 1.5Gb data in 1200 files. Processed locally, it takes 8 seconds. Processed from a different computer via WiFi, it takes 3:30 minutes._

**CHECKPOINT 2**, **CHECKPOINT 3** and **Finish line**: The rest of the program continues in a python environment. Make sure that all necessary imported libraries are installed. Here is a list (in alphabetical order) of the libraries required. Some of them possibly already exist in your environment. The rest you can `pip install` them or install them as you usually do.

`import base64`

`import binascii`

`import csv`

`import datetime`

`import http.client`

`import json`

`import os`

`import re`

`import requests`

`import struct`

`import time`

**Next step:** You need to edit the `Defynitions.py` file. You can find instructions in it. Remember that some files need to be the same as in `Definitions.cs` file. 

**Next step:** Considering that you setup the file's variables correctly, you may now run (whatever way you run your python programs) the file `TM_Daily_report.py`. From a terminal, jump into the project's directory and type 

`python3 TM_Daily_report.py`

If you have previously run the c# program, then the python part updates the local map file and the local PBs file. Depending on how many new maps there are, this procedure may take some seconds to complete.

If the c# part of this project has returned an autosaves file, then the python program processes it and renames it. 

_The API request getting map data from Nadeo servers has a limit of 100 maps per request. Between consecutive requests, a sleep time of 2 seconds is implemented in order to avoid flooding Nadeo with API requests._

The output includes data for all PBs achieved within the last 24 hours.

The program asks if you wish to see data from more maps. Only `Y` and `y` are accepted answers. All other chars or strings exit.

Type a string which is included in the map (or maps) name. All found maps, medal times and PBs, will be displayed. 


_That's it! Enjoy!_





