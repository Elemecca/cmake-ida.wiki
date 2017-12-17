
Set up a 64-bit wine prefix

### Install Visual C++ 2012 Update 4 Redist

Download the [VC++ 2012u4 redist][vc2012] and run it like this:

    wine vcredist_x64.exe /install /quiet /norestart

[vc2012]: https://www.microsoft.com/en-us/download/details.aspx?id=30679

### Install .NET Framework 4.5

Download [`dotNetFx45_Full_x86_x64.exe`][dotnet45] and run it like this:

    wine dotNetFx45_Full_x86_x64.exe /q /norestart

For more information see the [.NET Framework Deployment Guide for Developers][dotnetdev].

[dotnet45]: http://go.microsoft.com/fwlink/?LinkId=225702
[dotnetdev]: https://docs.microsoft.com/en-us/dotnet/framework/deployment/deployment-guide-for-developers

### Install Windows 7 SDK

Download [`GRMSDKX_EN_DVD.iso`][sdk7iso] (1.4 GB) and extract it. `7z` works well:

    7z x -oGRMSDKX_EN GRMSDKX_EN_DVD.iso

Then run the installer like this:

    wine GRMSDKX_EN/setup.exe -q -params:ADDLOCAL=ALL

For more details, see the [Microsoft Windows SDK for Windows 7 and .NET Framework 3.5 SP1 (ISO)][sdk7list] download page and [Installing Windows SDK 7.1 in Silent Mode][sdk7silent].

[sdk7iso]: http://download.microsoft.com/download/2/E/9/2E911956-F90F-4BFB-8231-E292A7B6F287/GRMSDKX_EN_DVD.iso
[sdk7list]: https://www.microsoft.com/en-us/download/details.aspx?id=18950
[sdk7silent]: https://support.microsoft.com/en-us/help/2498225/installing-windows-sdk-7-1-in-silent-mode