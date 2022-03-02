To get started, [download the source on GitHub](https://github.com/imagin-tech/Imagin.NET) or [head over to nuget](https://www.nuget.org/packages/Imagin.Common/).

# Requirements
- .NET Framework 4.8

# Install
## Install with binaries
> 1. Visit [the main project page](https://github.com/imagin-tech/Imagin.NET).
> 1. Download the source code.
> 1. Unzip the downloaded file.
> 1. Open the main solution file (this contains everything included in the project).
> 1. Build the solution.
> 1. Reference **Imagin.Common.dll** and **Imagin.Common.WPF.dll** found in `..\Imagin.Common\bin\Debug` and `..\Imagin.Common.WPF\bin\Debug`, respectively. 

## Install with Nuget (coming soon!)
> 1. [Download and install Nuget](https://marketplace.visualstudio.com/items?itemName=NuGetTeam.NuGetPackageManager).
> 1. Open your project solution file.
> 1. From the menu, navigate to `Tools/Library Package Manager/Package Manager Console`.
> 1. Run the command `Install-Package Imagin.Common -Version *.0.0`, then `Install-Package Imagin.Common.WPF -Version *.0.0`.

# Usage
Project-related components are referenced using any namespace with a prefix of `Imagin.Common.`. In XAML, specify the _xmlns_ `http://imagin.tech/imagin/wpf`.