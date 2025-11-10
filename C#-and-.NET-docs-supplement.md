To save us repeating our complaints about the lack of proper documentation under each section, let's agree to gather all the frustration here:
> AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA

Contribute to [the official docs](https://github.com/dotnet/docs) if possible.

## Allocation limits

Under .NET 8 (all of this is untested, just based on the docs and .NET issue tracker):
- The largest 1D byte array is `new byte[Array.MaxLength]`, `Array.MaxLength` being [hardcoded to `0x7FFF_FFC7`](https://github.com/dotnet/runtime/blob/5535e31a712343a63f5d7d796cd874e563e5ac14/src/libraries/System.Private.CoreLib/src/System/Array.cs#L2135-L2137) or just under 2 GiB. (Would probably want to alloc in 1 GiB chunks to have nice code, maybe even smaller to keep the GC happy.)
- The largest 1D struct array is `new T[Array.MaxLength]`. So its size is... unbounded since structs don't have a size limit apart from the stack size (and `[InlineArray]`'s poorly-documented 1 MiB cap). (TODO check there isn't an undocumented cap on struct size)
- The largest *n*-D byte array is `UNK()` (`LongLength` is `0xUNK` or UNK GiB).
- If a call would allocate beyond those limits (or the process' or machine's limits), an `OutOfMemoryException` will be thrown, which can be caught and handled [but definitely shouldn't be](https://learn.microsoft.com/dotnet/api/system.outofmemoryexception?view=net-8.0#remarks).
- All of that is on the managed heap. The default/global stack is OS-specific and [cannot be changed](https://github.com/dotnet/runtime/issues/107183): On Windows, it's 1.5 MiB [due to an oversight](https://github.com/dotnet/runtime/issues/96347#issuecomment-1871528297), and on Linux, it's inherited from the OS, [typically 8 MiB](https://github.com/dotnet/runtime/issues/33622#issuecomment-599462300).
	- The stack size for managed threads can be [specified on init](https://learn.microsoft.com/dotnet/api/system.threading.thread.-ctor?view=net-8.0#system-threading-thread-ctor(system-threading-threadstart-system-int32)), though as with all of this you may have an XY problem and should reconsider.
	- If a call would allocate beyond the stack size (or a call chain grows out of control), a `StackOverflowException` will be thrown, which [cannot be caught](https://learn.microsoft.com/dotnet/api/system.stackoverflowexception?view=net-8.0#remarks).

Under Mono (x64 unless specified and without `gcAllowVeryLargeObjects`, TODO see if Mono respects that):
- The largest 1D byte array is `new byte[int.MaxValue]` (just under 2 GiB), as there is no way to instantiate an array with a larger size (`Array.CreateInstance(typeof(T), 0x8000_0000L)` will throw `ArgumentOutOfRangeException: Arrays larger than 2GB are not supported.`, which I suppose is technically incorrect).
- Similarly, the largest 1D struct array is `new T[int.MaxValue]`. So its size is... unbounded since structs on the heap don't have a size limit.
- The largest *n*-D byte array is `new byte[2, 0x7FFF_FFE6]` (`LongLength` is `0xFFFF_FFCC` or just under 4 GiB). Allocating a single byte more gives an OoME. Multidimensional arrays of other structs appear to also be limited to `0xFFFF_FFCC` octets.
- If a call would allocate beyond those limits (or the process' or machine's limits), the relevant builtin method will throw an `OutOfMemoryException`, which can be caught and handled [but definitely shouldn't be](https://learn.microsoft.com/dotnet/api/system.outofmemoryexception?view=netframework-4.8#remarks).
- All of that is on the managed heap. The default/global stack is UNK MiB large and can be changed [externally with `ulimit`](https://github.com/dotnet/runtime/issues/96347#issuecomment-1981511546) (a builtin in most POSIX shells, including BASH), but not with Roslyn.
	- The stack size for managed threads can be [specified on init](https://learn.microsoft.com/dotnet/api/system.threading.thread.-ctor?view=netframework-4.8#system-threading-thread-ctor(system-threading-threadstart-system-int32)), though as with all of this you may have an XY problem and should reconsider. The max. is [1 MiB / 2 MiB (32-bit/64-bit hosts)](https://stackoverflow.com/a/19909421), and there is a [hack to bypass the limit](https://stackoverflow.com/a/48003390) (untested).
	- If a `stackalloc` call would allocate beyond those limits (with `stackalloc`; TODO check this), or a call chain grows out of control, a `StackOverflowException` will be thrown, which [cannot be caught](https://learn.microsoft.com/dotnet/api/system.stackoverflowexception?view=netframework-4.8#remarks).

Under .NET Framework on Windows (x64 unless specified):
- Untested, but I'm guessing it's probably the same as Mono so long as the [`gcAllowVeryLargeObjects`](https://learn.microsoft.com/dotnet/framework/configure-apps/file-schema/runtime/gcallowverylargeobjects-element) is enabled in the runtime config, going by those docs and [this blog post](https://www.centerspace.net/large-matrices-and-vectors).
	- Or maybe not; see [this SO answer](https://stackoverflow.com/a/34413257) and the comment below it.
- The default/global stack is 1 MiB, specified in a PE header. This can be changed [externally with `EDITBIN`](https://stackoverflow.com/a/54584830), but not with Roslyn nor at runtime in any way.
	- The stack size for managed threads [defaults to 1 MiB / 4 MiB (x86/x64)](https://stackoverflow.com/a/5507910) (TODO surely there's an official source) can be [specified on init](https://learn.microsoft.com/dotnet/api/system.threading.thread.-ctor?view=netframework-4.8#system-threading-thread-ctor(system-threading-threadstart-system-int32)), though as with all of this you may have an XY problem and should reconsider. The max. is UNK MiB (default AppDomain; 1 MiB if untrusted) and the min. [seems to be OS-dependent](https://learn.microsoft.com/dotnet/api/system.threading.thread.-ctor?view=netframework-4.8#system-threading-thread-ctor(system-threading-threadstart-system-int32)) but was [~256 KiB on Vista](https://techcommunity.microsoft.com/t5/windows-blog-archive/pushing-the-limits-of-windows-processes-and-threads/ba-p/723824) and presumably hasn't been changed since.
	- If a call would allocate beyond the stack size (or a call chain grows out of control), a `StackOverflowException` will be thrown, which [cannot be caught](https://learn.microsoft.com/dotnet/api/system.stackoverflowexception?view=netframework-4.8#remarks).
- It should be no surprise that all these limits were inherited from native Win32. Thankfully modern .NET is deviating from that where necessary.

## BCL source

The API reference on Microsoft Learn (formerly MSDN) now links to the source in most places, but of course that's for modern .NET.
- For .NET Framework, search [the Reference Source repo](https://github.com/microsoft/referencesource).
- For Mono... [try this](https://github.com/mono/mono/tree/main/mcs/class/corlib) IDK.
- And for modern .NET where the links are missing, you can search the BCL with the new [.NET Source Browser](https://source.dot.net) or [on GitHub like so](https://github.com/search?q=repo%3Adotnet%2Fruntime%20path%3Asrc%2Flibraries%2FSystem.Private.CoreLib%2Fsrc%2F**%2F*.cs&type=code).

## Const (byte/primitive) arrays

Not allowed as either array nor `Span`, despite string literals now effectively having the type `const ReadOnlySpan<char>`,
and despite arrays of primitive types being [allowed for attribute parameters](https://learn.microsoft.com/dotnet/csharp/advanced-topics/reflection-and-attributes/attribute-tutorial#add-attributes-to-code) since forever.
Use `static readonly` and weep.

## Const structs

Not allowed, even if they meet the [criteria for unmanaged types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/unmanaged-types) and are littered with [explicit layout attributes](https://learn.microsoft.com/dotnet/standard/native-interop/customize-struct-marshalling).
First-class'd structs are no different, so fields of type `ValueTuple`, `Range`, and as noted above, `Span` cannot be `const`.
Also `ref structs`, which makes slightly more sense. That's probably only because you'd be able to get a reference to a `ref struct` on the heap, something which shouldn't exist, by using reflection.

## Deceptive collection type names

`IReadOnly{Collection,Dictionary,List,Set}` are for getting read-only views of the collections that implement them. They do not mean the collection is immutable (there are [separate classes](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-6.0) for that). The same goes for `ReadOnlySpan`.

> Kotlin got this right by calling its interfaces e.g. `List`/`MutableList` instead of `IReadOnlyList`/`IList`. (And it also fixed the inheritance hierarchy.)

## Featureset is determined by language level AND target

see [feature matrix](https://github.com/TASEmulators/BizHawk/wiki/Available-C%23-and-.NET-features) page

## Guarded `default` in `switch` statements

You can only have 1 `default:` branch (not to be confused with `case default:`), but you can't simply add a guard clause: `case _ when ...:` doesn't work. However, `case var _ when ...:` does.

## `MemoryMarshal.Cast` can't be used with reference types

See [this SO answer](https://stackoverflow.com/a/79146967). tl;dr: It's possible in .NET Core only.

<details>
<summary>full implementations of extension methods for later</summary>

```csharp
public static Span<TTo> Cast<TFrom, TTo>(Span<TFrom> span)
	where TTo: class
	where TFrom: class
{
	if (typeof(TTo).IsAssignableFrom(typeof(TFrom))) throw new InvalidCastException();
	return UnsafeDowncast<TFrom, TTo>(span);
}

public static ReadOnlySpan<TTo> Cast<TFrom, TTo>(ReadOnlySpan<TFrom> span)
	where TTo: class
	where TFrom: class
{
	if (typeof(TTo).IsAssignableFrom(typeof(TFrom))) throw new InvalidCastException();
	return UnsafeDowncast<TFrom, TTo>(span);
}

public static Span<TBase> CastUp<TDerived, TBase>(Span<TDerived> span)
	where TBase: class
	where TDerived: class, TBase
	=> UnsafeDowncast<TDerived, TBase>(span);

public static ReadOnlySpan<TBase> CastUp<TDerived, TBase>(ReadOnlySpan<TDerived> span)
	where TBase: class
	where TDerived: class, TBase
	=> UnsafeDowncast<TDerived, TBase>(span);

public static Span<TTo> UnsafeDowncast<TFrom, TTo>(Span<TFrom> span)
	where TTo: class
	where TFrom: class
	=> MemoryMarshal.CreateSpan<TTo>(
		ref Unsafe.As<TFrom, TTo>(ref MemoryMarshal.GetReference(span)),
		span.Length);

public static ReadOnlySpan<TTo> UnsafeDowncast<TFrom, TTo>(ReadOnlySpan<TFrom> span)
	where TTo: class
	where TFrom: class
	=> MemoryMarshal.CreateReadOnlySpan<TTo>(
		ref Unsafe.As<TFrom, TTo>(ref MemoryMarshal.GetReference(span)),
		span.Length);
```
</details>

## MSBuild `Condition` placement

On (older versions of?) VS, `Condition` is ignored if placed on a property/item.
It's also limited to a certain subset of expressions when placed on a `<PackageReference/>` (according to [docs](https://learn.microsoft.com/nuget/consume-packages/package-references-in-project-files#adding-a-packagereference-condition) circa .NET 8).
Create a dedicated `<PropertyGroup/>`/`<ItemGroup/>`.

## MSBuild project evaluation (without build)

[`dotnet publish --getProperty`](https://learn.microsoft.com/visualstudio/msbuild/evaluate-items-and-properties#use-command-line-options-to-output-values)

Example:
```
$> dotnet publish --getProperty:TargetFrameworkIdentifier src/BizHawk.Emulation.Common/BizHawk.Emulation.Common.csproj
.NETStandard
$> dotnet publish --getProperty:TargetFrameworkIdentifier src/BizHawk.WinForms.Controls/BizHawk.WinForms.Controls.csproj
.NETFramework
$> dotnet publish --getProperty:TargetFrameworkIdentifier -p:ExecProjTargetFrameworkOverride=net8.0 src/BizHawk.WinForms.Controls/BizHawk.WinForms.Controls.csproj
.NETCoreApp
```

## MSBuild path properties

Always use `$(MSBuildProjectDirectory)` rather than `$(ProjectDir)` (note that the former doesn't include a trailing slash), because when `<Import/>`ing a `.props` file, `$(ProjectDir)` is unset. <!-- TODO only during property evaluation? -->
(`$(SolutionDir)` *is* set, but that should be avoided even in the main solution.)

Use `$(TargetPath)` rather than reconstructing e.g. `$(OutputPath)$(MSBuildProjectName).dll`.

## `Newtonsoft.Json` footguns

`byte[]` is [*intentionally hardcoded*](https://github.com/JamesNK/Newtonsoft.Json/issues/1869#issuecomment-429588794) to serialise to a base64 string (as opposed to a list, like `short[]`, `int[]`, etc. are). The only workaround is to implement `JsonConverter` ([already done](https://github.com/TASEmulators/BizHawk/blob/484e1fee7805c3b54b606290a4dd45ad842df4d2/src/BizHawk.Emulation.Common/U8ArrayAsNormalJSONListConverter.cs#L23)), then either [mark the field/prop](https://github.com/TASEmulators/BizHawk/blob/484e1fee7805c3b54b606290a4dd45ad842df4d2/src/BizHawk.Emulation.Cores/Consoles/Nintendo/NES/NES.ISettable.cs#L65), or pass [this](https://github.com/TASEmulators/BizHawk/blob/484e1fee7805c3b54b606290a4dd45ad842df4d2/src/BizHawk.Emulation.Common/U8ArrayAsNormalJSONListConverter.cs#L12) in the serialiser settings. (This behaviour [also made it into `System.Text.Json`](https://github.com/dotnet/runtime/issues/89024#issuecomment-1638489257).)

If a string literal contains a date, *even if it's being deserialised to a string*, it will first be [deserialised to a date, timezone-corrected, and re-serialised](https://github.com/JamesNK/Newtonsoft.Json/issues/862).

## NuGet resources are all for old CLI

[up-to-date docs on MSDN](https://learn.microsoft.com/nuget/consume-packages/install-use-packages-dotnet-cli)

`dotnet list $PWD/BizHawk.sln package --outdated` will list outdated `<PackageReference/>`s (betas are **ignored** without `--include-prerelease`—if there are only betas published, it sees no releases and prints "Not found"). There is no built-in command for updating them automatically.

## NUL-terminated strings

.NET will happily include NUL (`(char) 0`) in a string if you use `String..ctor(char[])`.
WinForms' `Label.Text` stops reading at the first NUL for measurement/rendering, at least under Mono.

## `[Obsolete]` only works on base declarations

See ~~dotnet/csharplang#2652~~ [dotnet/csharplang#8937](https://github.com/dotnet/csharplang/issues/8937) (something something [convenient place](https://github.com/dotnet/maui/discussions/339#discussioncomment-345659)).

We have the diagnostic `CS0809` enabled to help avoid this mistake, but [even that's not foolproof](https://github.com/dotnet/roslyn/issues/78548).

## Out-of-range `Span` slices throw `ArgumentOutOfRangeException` with wrong param name

See [dotnet/runtime#53622](https://github.com/dotnet/runtime/issues/53622)/[dotnet/runtime#90939](https://github.com/dotnet/runtime/issues/90939).

## Preprocessor TFM constants and .NET Standard

The table [here](https://learn.microsoft.com/dotnet/csharp/language-reference/preprocessor-directives#conditional-compilation) is good for reference, but mind the note hidden at the bottom:
> The `NETSTANDARD<x>_<y>_OR_GREATER` symbols are only defined for .NET Standard targets, and not for targets that implement .NET Standard [...]

That is, you must use `#if !(NETSTANDARD2_1_OR_GREATER || NETCOREAPP2_1_OR_GREATER)` and not just `#if !NETSTANDARD2_1_OR_GREATER`.

## Signed/Unsigned byte array casting

As Jon Skeet himself explains [here](https://stackoverflow.com/a/11039703), "Even though in C# you can't cast a `byte[]` to an `sbyte[]` directly, the CLR allows it". This leads to some weird behaviour, since the compiler is hardcoded to replace *only some* type checks with consts.

## `String.GetHashCode` stability

The `GetHashCode` implementation for strings does not reflect the string's contents, and as such, the hash not stable between program instances.
We have [a `StableStringHash` extension](https://github.com/TASEmulators/BizHawk/blob/de09c513cc8bdb31ecbe03831b36cb0303bc59d2/src/BizHawk.Common/Extensions/StringExtensions.cs#L125) copied from MSBuild.

It seems that `Guid`'s implementation *is* stable across instances, and even across Mono and .NET 6+ implementations. It also gives `0` for `Guid.Empty` which is nice.

## `System.Drawing.Color.*` rendered

[Docs for `Color`](https://learn.microsoft.com/dotnet/api/system.drawing.color?view=netframework-4.8) don't include any pictures, so [here's a nice chart](https://user-images.githubusercontent.com/13409956/226146254-9a6fc384-c822-41e8-ae6a-3106f9e2986c.svg).

## `System.Drawing.Text.GenericFontFamilies` rendered

![GenericFontFamilies_Mono](https://github.com/user-attachments/assets/ce6f82e3-2908-416d-ba4e-8e15a9373a73)

## `System.Drawing.SystemIcons` rendered

[Docs for `SystemIcons`](https://learn.microsoft.com/dotnet/api/system.drawing.systemicons?view=netframework-4.8) don't include any pictures, so here they are (Win10, Mono 6.12.x):

![SystemIcons_Win10](https://user-images.githubusercontent.com/13409956/217321727-b3527c87-3ad9-44bb-8276-01afde65a939.png)
![SystemIcons_Mono](https://user-images.githubusercontent.com/13409956/217311223-0d6acd76-203b-4694-9f45-4e4b8acc184b.png)

Notice also the default window icon (`Form.Icon`): on Windows, it's a distinct icon; on Mono (not shown in the screenshot), it resembles `SystemIcon.Application`.
From 2.9, EmuHawk overrides the default to be the same businessbird logo as the executable.

## `[ThreadStatic]` field initialisation

Per [docs](https://learn.microsoft.com/dotnet/api/system.threadstaticattribute?view=netstandard-2.0#remarks) ([simpler](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2019#rule-description)), static fields initialisation is moved to the static constructor in IL, which runs on at most 1 thread, so a `[ThreadStatic]` field will be `default` on all other threads if initialised in the usual way.

Incorrect usage in BizHawk *should* be flagged with CA2019, but apparently it's not working in CI.

## Type casting

There are two types of casts in C#: the C-style `(T) o` throws if the object is not of the desired type, whereas `o as T` evaluates to `null` if it's not of the desired type. There's no '?' in this `null`-producing operator (this is probably only confusing if you use Kotlin).

If an object being the wrong type is *exceptional*—the method can't handle it gracefully—then throw a type cast *exception* straight away. Having it reported as an NRE when there's no `null` in sight just frustrates debugging efforts.

## Type constraints (`where` clauses)

`class` in `where` clauses does not mean "not abstract", it means "reference type". Similarly, `struct` means "value type". There's a lot of complexity re: nullability, so [check the docs](https://learn.microsoft.com/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters) if you're writing a generic method.

TODO euler diagram

## WinForms `Control.ResumeLayout` footgun

```csharp
// works
groupBox.ResumeLayout(performLayout: false);
groupBox.PerformLayout();
// breaks subtly
groupBox.ResumeLayout(performLayout: true);
```