# IDE #
* Visual Studio 2015 or 2017
* Text Templates (T4) for Visual Studio [2015](http://msdn.microsoft.com/en-us/library/bb126445.aspx) or [2017](https://docs.microsoft.com/en-us/visualstudio/modeling/code-generation-and-t4-text-templates?view=vs-2017)
* [Microsoft Visual Studio 2015 SDK](https://msdn.microsoft.com/en-us/library/mt683786.aspx) or [Microsoft Visual Studio 2017 SDK](https://docs.microsoft.com/en-us/visualstudio/extensibility/installing-the-visual-studio-sdk?view=vs-2017). Prerequisite for Modeling SDK.
* [Modeling SDK for Microsoft Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48148) or [Modeling SDK for Microsoft Visual Studio 2017](https://devblogs.microsoft.com/devops/the-visual-studio-modeling-sdk-is-now-available-with-visual-studio-2017/). Used for T4 transformation support in MSBuild

# .NET #
* [Code Contracts](http://research.microsoft.com/en-us/projects/contracts/). ***Optional***. Heavily used throughout our .NET code. However, as of 2020 we've started moving away from this since it is no longer supported by Microsoft, newer .NET frameworks, or Visual Studio 2017 and later. We now have stub interfaces that provide *bare minimum* functionality when building under Visual Studio 2017 and later.
* [ICSharpCode.SharpZipLib](http://icsharpcode.github.io/SharpZipLib/). ***Optional***. Used by KSoft.Compression.
    * NOTE: Place AnyCPU binaries in your "$(VitaRootDir)shared\external_libraries\" folder, as the binaries aren't committed to any of our repositories