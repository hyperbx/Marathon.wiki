
# Windows

### Pre-requisites
- Windows 10 (x64) version 1909 or later
- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)
- [.NET 6.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-6.0.200-windows-x64-installer) *(this can be retrieved via Visual Studio Installer)*

## Visual Studio
1. Clone Marathon.
```
git clone https://github.com/Big-Endian-32/Marathon.git
```
2. Open `Marathon.sln` in Visual Studio 2022.
3. Build or publish for the necessary configuration.

# Linux

### Pre-requisites
- [.NET 6.0 SDK](https://docs.microsoft.com/dotnet/core/install/linux?WT.mc_id=dotnet-35129-website)

## Command Line
Run any of the following commands from the root of the solution.

Available configurations;
- Debug
- Release

### Windows (x86)
```
dotnet publish /p:Configuration=Release /p:PublishProfile=win-x86
```

### Windows (x64)
```
dotnet publish /p:Configuration=Release /p:PublishProfile=win-x64
```

### Linux
```
dotnet publish /p:Configuration=Release /p:PublishProfile=linux-x64
```

### macOS
```
dotnet publish /p:Configuration=Release /p:PublishProfile=osx-x64
```

The compiled binaries will be located in `./bin/$Configuration/net-6.0/$PublishProfile/` for their respective platforms. See `./bin/Publish/$PublishProfile/` for more shippable binaries.

# macOS

### Pre-requisites
- [.NET 6.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-6.0.200-macos-x64-installer)

## Command Line
See the [Command Line](https://github.com/Big-Endian-32/Marathon/wiki/Building#command-line) section under Linux.
