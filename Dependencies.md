# Main solution

Graph of `<ProjectReference/>`s, as of 2.10 (TODO [change in 2.11.1 dev](https://github.com/TASEmulators/BizHawk/commit/bdbf4c26cb3e1e81547b8f992230d2e4170bad30)):  
<img width="800" alt="bizhawk.dot.png" src="https://github.com/user-attachments/assets/1f3e2b4d-01df-4f68-bb03-1558fd2df8a4" />

Color | Legend
--:|:--
green | *Standard*
blue | *Framework*
red | *Framework* via *Standard*&dagger;

`-NRT` on a project indicates it has [nullable reference types](https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references) disabled by default.

&dagger; doesn't cause issues if the *Standard* library is itself consumed in a *Framework* library or executable, see [docs](https://learn.microsoft.com/en-us/dotnet/core/porting/third-party-deps#net-framework-compatibility-mode)

<details>
<summary>source</summary>

For use with Graphviz' `dot`.

```dot
// BizHawk project dependency graph as of 2.11
digraph G {
	bgcolor = "transparent";
	fontcolor = "#FFFFFF";
	fontname = "Arial";
	labelloc = "b";
	mclimit = 10.0;
	pad = 0.2;
	rankdir = "BT";
	edge [ penwidth = 1.5; ];
	node [ fontcolor = "#FFFFFF"; fontname = "Arial"; shape = "box"; style = "filled"; ];
	subgraph netstandard {
		node [ color = "#007F00"; ];
		"BizHawk.Bizware.Audio" [ label = "bh.Bizware.Audio\n-NRT" ];
		"BizHawk.Bizware.Graphics" [ label = "bh.Bizware.Graphics\n-NRT" ];
		"BizHawk.Bizware.Input" [ label = "bh.Bizware.Input\n-NRT" ];
		"BizHawk.Client.Common" [ label = "bh.Client.Common\n-NRT" ];
		"BizHawk.Common";
		"BizHawk.Emulation.Common" [ label = "bh.Emulation.Common" ];
		"BizHawk.Emulation.Cores" [ label = "bh.Emulation.Cores\n-NRT" ];
		"BizHawk.Emulation.DiscSystem" [ label = "bh.Emulation.DiscSystem\n-NRT" ];
	}

	subgraph netframework {
		node [ color = "#00009F"; ];
		"BizHawk.BizInvoke";
		"BizHawk.Bizware.Graphics.Controls" [ label = "bh.Bizware.Graphics.Controls\n-NRT" ];
		"BizHawk.WinForms.Controls" [ label = "bh.WinForms.Controls" ];
		subgraph cluster_executable {
			bgcolor = "#3F3F3F7F";
			color = "#FFFFFF7F";
			label = "Executable projects";
			"BizHawk.Bizware.Test" [ label = "bh.Bizware.Test" ];
			"BizHawk.Client.DiscoHawk" [ label = "bh.cl.DiscoHawk\n-NRT" ];
			"BizHawk.Client.EmuHawk" [ label = "bh.cl.EmuHawk\n-NRT" ];
		}
		subgraph cluster_test {
			bgcolor = "#3F3F3F7F";
			color = "#FFFFFF7F";
			label = "Test projects";
			"BizHawk.Tests.Client.Common" [ label = "bh.Tests.Client.Common" ];
			"BizHawk.Tests.Common" [ label = "bh.Tests.Common" ];
			"BizHawk.Tests.Emulation.Common" [ label = "bh.Tests.Emulation.Common" ];
			"BizHawk.Tests.Testroms.GB" [ label = "bh.ts.Testroms.GB" ];
			"BizHawk.Tests.Testroms.GB.GambatteSuite" [ label = "bh.ts.Testroms.GB.GambatteSuite" ];
		}
	}

	subgraph netstandard_deps {
		edge [ color = "#007F00"; ];
		"BizHawk.Bizware.Graphics" -> "BizHawk.Bizware.Graphics.Controls";
		"BizHawk.Bizware.Graphics" -> "BizHawk.Client.Common";
		"BizHawk.Bizware.Input" -> "BizHawk.Client.Common";
		"BizHawk.Client.Common" -> "BizHawk.Bizware.Audio";
		"BizHawk.Client.Common" -> "BizHawk.Tests.Client.Common";
		"BizHawk.Client.Common" -> "BizHawk.Tests.Testroms.GB";
		"BizHawk.Common" -> "BizHawk.BizInvoke";
		"BizHawk.Common" -> "BizHawk.Bizware.Graphics";
		"BizHawk.Common" -> "BizHawk.Bizware.Input";
		"BizHawk.Common" -> "BizHawk.Emulation.DiscSystem";
		"BizHawk.Common" -> "BizHawk.Tests.Common";
		"BizHawk.Common" -> "BizHawk.WinForms.Controls";
		"BizHawk.Emulation.Common" -> "BizHawk.Emulation.Cores";
		"BizHawk.Emulation.Common" -> "BizHawk.Tests.Emulation.Common";
		"BizHawk.Emulation.Cores" -> "BizHawk.Client.Common";
		"BizHawk.Emulation.DiscSystem" -> "BizHawk.Client.DiscoHawk";
		"BizHawk.Emulation.DiscSystem" -> "BizHawk.Emulation.Cores";
	}

	subgraph netframework_deps {
		edge [ color = "#00009F"; ];
		"BizHawk.BizInvoke" -> "BizHawk.Emulation.Common" [ color = "#9F0000"; ];
		"BizHawk.Bizware.Audio" -> "BizHawk.Client.EmuHawk";
		"BizHawk.Bizware.Graphics.Controls" -> "BizHawk.Bizware.Test";
		"BizHawk.Bizware.Graphics.Controls" -> "BizHawk.Client.EmuHawk";
		"BizHawk.Tests.Common" -> "BizHawk.Tests.Client.Common";
		"BizHawk.Tests.Common" -> "BizHawk.Tests.Emulation.Common";
		"BizHawk.Tests.Testroms.GB" -> "BizHawk.Tests.Testroms.GB.GambatteSuite";
		"BizHawk.WinForms.Controls" -> "BizHawk.Client.EmuHawk";
	}
}
```
</details>