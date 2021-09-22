Because we tend to work with the latest .Net versions to be on track with the newest features sometimes we are stuck with problems. On this page, we are going to document them and write the solutions.

## .Net 6 RC1 and VS2022

We are targeting multiple frameworks with Blazorise, `net5.0;net6.0`. Since there were a lot of changes in `net6.0` the build might fail. To make it work please confirm that you have the following.

1. Install **.Net 6 RC2** if you're building NuGet packages with `dotnet pack`

  - night build available from https://github.com/dotnet/installer

2. Open **Environment Variables** on your system and under the **System variables** you need to have `MSBuildSDKsPath` with the value

  - `C:\Program Files\dotnet\sdk\6.0.100-rc.1.21463.6\Sdks` or
  - `C:\Program Files\dotnet\sdk\6.0.100-rc.2.21471.21\Sdks` if you're building nuget packages with `dotnet pack`