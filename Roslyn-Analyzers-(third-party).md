As a reminder, the project files' include graph looks like:
```
/Common.props
├─ /ExternalProjects/LibCommon.props
│   ├─ /ExternalProjects/FlatBuffers.GenOutput/FlatBuffers.GenOutput.csproj
│   ├─ /ExternalProjects/iso-parser/ISOParser.csproj
│   ├─ /ExternalProjects/NLua/NLua.csproj
│   ├─ /ExternalProjects/PcxFileTypePlugin.HawkQuantizer/PcxFileTypePlugin.HawkQuantizer.csproj
│   └─ /ExternalProjects/AnalyzersCommon.props
│       ├─ /ExternalProjects/BizHawk.Analyzer/BizHawk.Analyzer.csproj
│       │   └─ /ExternalProjects/BizHawk.AnalyzersTests/BizHawk.AnalyzersTests.csproj
│       ├─ /ExternalProjects/BizHawk.SrcGen.ReflectionCache/BizHawk.SrcGen.ReflectionCache.csproj
│       ├─ /ExternalProjects/BizHawk.SrcGen.SettingsUtil/BizHawk.SrcGen.SettingsUtil.csproj
│       └─ /ExternalProjects/BizHawk.SrcGen.VersionInfo/BizHawk.SrcGen.VersionInfo.csproj
├─ /src/MainSlnCommon.props
│   ├─ /src/BizHawk.Common/BizHawk.Common.csproj
│   ├─ ... (other main solution projects)
│   ├─ /src/TestProjects.props
│   │   ├─ /src/BizHawk.Tests/BizHawk.Tests.csproj
│   │   └─ ... (testroms projects)
│   ├─ /src/BizHawk.Bizware.Test/BizHawk.Bizware.Test.csproj
│   └─ /src/MainSlnExecutable.props
│       ├─ /src/BizHawk.Client.DiscoHawk/BizHawk.Client.DiscoHawk.csproj
│       └─ /src/BizHawk.Client.EmuHawk/BizHawk.Client.EmuHawk.csproj
├─ /ExternalProjects/TestromSuiteReportProcessor/TestromSuiteReportProcessor.csproj
└─ /ExternalToolProjects/ExtToolCommon.props
    ├─ /ExternalToolProjects/HelloWorld/HelloWorld.csproj (also imports NET48ExternalToolForm.targets)
    └─ ... (other ext. tools)
```
`/Common.props` enables the .NET Analyzers and StyleCop, and imports BizHawk.Analyzer and some third-party Analyzers.
See [Dependencies](https://github.com/TASEmulators/BizHawk/wiki/Dependencies#main-solution) for the graph of every project in the main solution.

You can tell the Analyzers are working if `;;` is flagged with "MA0037: Remove empty statement".
> Note: All Analyzers *except StyleCop* should run by default. You can enable StyleCop with `-p:RunStyleCop=true`.

The enabled Analyzers are:
- .NET SDK
	- `Microsoft.CodeAnalysis.NetAnalyzers`, [docs](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/)
	- [docs](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/style-rules/) for `IDExxxx`
	- NRTs, including attributes thanks to `Nullable` polyfill
- `DotNetAnalyzers.DocumentationAnalyzers`, [docs](https://github.com/DotNetAnalyzers/DocumentationAnalyzers/blob/master/DOCUMENTATION.md)
- `Menees.Analyzers`, [docs](https://github.com/menees/Analyzers/blob/master/README.md)
- `Meziantou.Analyzer`, [docs](https://github.com/meziantou/Meziantou.Analyzer/blob/main/README.md)
- `MSTest.Analyzers`, [docs](https://github.com/microsoft/testfx/blob/main/src/Analyzers/MSTest.Analyzers/AnalyzerReleases.Shipped.md)
- `Roslynator.Analyzers`, [docs](https://josefpihrt.github.io/docs/roslynator/analyzers/)
- `StyleCop.Analyzers`, [docs](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/tree/master/documentation)
- `Microsoft.CodeAnalysis.BannedApiAnalyzers` (only enabled in main solution), [docs](https://github.com/dotnet/roslyn/blob/main/src/RoslynAnalyzers/Microsoft.CodeAnalysis.BannedApiAnalyzers/BannedApiAnalyzers.Help.md)
- [`BizHawk.Analyzer`](https://github.com/TASEmulators/BizHawk/tree/master/ExternalProjects/BizHawk.Analyzer)