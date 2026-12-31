# Agent start here

First-stop brief for a coding agent with no prior context on this repository. Facts were checked against version 2.1.1. Recount anything you quote, such as test totals.

## What this is

`EccentricWare.Web3.DataTypes` is a .NET 10 NuGet library of EVM and Solana primitives:

- immutable value types: `Address`, `Hash32`, `HexBytes`, `FunctionSelector`, `InstructionDiscriminator`, `Signature`, `HexBigInteger`, `uint256`, `int256`;
- `System.Text.Json` converters and EF Core value converters for them;
- a strict RLP codec and a strict Solidity ABI codec;
- EVM adapters: transaction envelopes, nested calls and EIP-7702 authorisation lists;
- utilities: address sets, bulk search, Keccak-256, low-level parsing.

It has no RPC client, key handling, signing or signature verification. Its only package dependency is `Microsoft.EntityFrameworkCore`.

## Read order

1. [AGENTS.md](AGENTS.md): the binding rules. It wins over this file on any conflict.
2. [docs/datatypes-agent-context.md](docs/datatypes-agent-context.md): every public type and member with a one-line description. It is large, so load only the section you need.
3. The guide for the area you are changing (below).
4. [README.md](README.md): the consumer page shown on NuGet.org, and the only guide for value types and converters.

| Area | Guides in `docs/` |
| --- | --- |
| RLP | [API](docs/rlp-api.md), [EVM integration](docs/rlp-integration.md), [wire format](docs/rlp-wire-format.md), [security](docs/rlp-security.md), [performance](docs/rlp-performance.md) |
| ABI | [API](docs/abi-api.md), [wire format](docs/abi-wire-format.md), [security](docs/abi-security.md), [integration](docs/abi-integration.md), [conformance](docs/abi-conformance.md), [design notes](docs/abi-design-notes.md), [performance](docs/abi-performance.md) |
| Design specifications | [docs/specs/](docs/specs/). The code can differ: the API guides and design notes record the deviations. |

## Repository map

| Path | Contents |
| --- | --- |
| `EccentricWare.Web3.DataTypes/` | The library, the only packed project. Value types at the root; `ABI/`, `Rlp/`, `JsonConverters/`, `ValueConverters/`, `Comparers/`, `Utils/`. |
| `Eccentricware.Web3.DataTypes.Test/` | MSTest suite, one folder per area. Note the lower-case `w` in `Eccentricware`: paths are case-sensitive on Linux. |
| `EccentricWare.Web3.DataTypes.Benchmarks/` | BenchmarkDotNet suites; see [its README](EccentricWare.Web3.DataTypes.Benchmarks/README.md). CI builds but never runs them. |
| `docs/` | Guides, specifications and the API context document. |
| `.github/workflows/` | `ci.yml` (tests) and `publish.yml` (NuGet release). |
| `Directory.Build.props` | Warnings are errors; holds the overflow-checking switch. |

## Commands

Run from the repository root with the .NET 10 SDK.

| Task | Command |
| --- | --- |
| Build everything | `dotnet build EccentricWare.Web3.DataTypes.slnx -c Release` |
| Test | `dotnet test Eccentricware.Web3.DataTypes.Test -c Release` |
| Test scalar fallbacks | `DOTNET_EnableAVX2=0 dotnet test Eccentricware.Web3.DataTypes.Test -c Release`, then again with `DOTNET_EnableHWIntrinsic=0` |
| Pack | `dotnet pack EccentricWare.Web3.DataTypes -c Release -o <directory outside the repository>` (gives a `.nupkg` and a `.snupkg`) |
| Benchmarks (quiet machine) | `dotnet run -c Release --project EccentricWare.Web3.DataTypes.Benchmarks -- --filter "*Name*"` |

The overflow-checked CI job compiles the library with C# overflow checking on, then runs the RLP and ABI tests:

```bash
dotnet build Eccentricware.Web3.DataTypes.Test -c Release --no-incremental -p:RlpCheckedArithmetic=true
RLP_EXPECT_CHECKED_BUILD=1 dotnet test Eccentricware.Web3.DataTypes.Test -c Release --no-build -p:RlpCheckedArithmetic=true --filter "FullyQualifiedName~Rlp"
RLP_EXPECT_CHECKED_BUILD=1 dotnet test Eccentricware.Web3.DataTypes.Test -c Release --no-build -p:RlpCheckedArithmetic=true --filter "FullyQualifiedName~Tests.ABI|FullyQualifiedName~CheckedArithmeticBuildGuardTests"
```

**Rebuild afterwards** with `dotnet build EccentricWare.Web3.DataTypes.slnx -c Release --no-incremental`. Otherwise the checked binaries stay in `bin/`, and many non-RLP, non-ABI tests fail for no real reason.

CI runs on Linux (x64 and arm64), Windows (x64) and macOS (arm64). Behaviour can differ by platform, so a local pass on x64 is not proof. There is no `global.json`, so runners build with the newest SDK they have preinstalled, not only the 10.0.x the workflows install.

On Linux arm64, `dotnet test` with a recent SDK can exit 1 after every test passes ("test session artifacts were not saved", [microsoft/vstest#16657](https://github.com/microsoft/vstest/issues/16657)). `ci.yml` sets `VSTEST_DISABLE_ARTIFACTS_DIRECTORY_VERIFICATION=1` on that runner until the fixed SDK ships.

## Invariants

- Value types are immutable and thread-safe, and `default` is a valid zero or empty value.
- Span-based `TryFormat`, `TryParse` of the fixed-width types, equality and codec decode and encode do not allocate. `ToString`, and parsing into `HexBytes` or `HexBigInteger`, allocate the result.
- The RLP and ABI codecs report untrusted-input failures through status values, not exceptions, and never read out of bounds.
- The codecs are strict: only canonical encodings are accepted. There is no permissive fallback.
- `TryFormat` returns `false` only for a destination that is too small. An unknown format throws `FormatException`: returning `false` makes string interpolation retry with ever larger buffers.
- Stored EF Core layouts and JSON forms are consumer data contracts. Changing them breaks existing rows and payloads.

## Changing behaviour safely

- A fix starts with a test that fails for the reported reason.
- Some guard tests fail until new code is registered: each `ThrowHelper` method needs a row in `Utils/ThrowHelperTests.cs`, and value converter policy tests discover every EF converter by reflection. A new JSON converter is not detected: add it to `JsonConverters/Support/JsonConverterCase.cs` by hand.
- `ABI/ABIDocumentationSampleTests.cs` holds re-typed copies of the ABI samples in `README.md`, `docs/abi-api.md` and `docs/abi-integration.md`, and checks a few properties of the README's ABI section. Change a sample and its copy together. Do not assume other samples are checked.
- Allocation tests measure `GC.GetAllocatedBytesForCurrentThread`. Warm up, take several samples and add `[DoNotParallelize]`: one-off non-zero counts have been seen in CI, cause unconfirmed.
- Tests that need about 1 GiB arrays run serially and report inconclusive on small machines.
- Both `Fuzz/Corpus` folders in the test project are replayed on every run. RLP's holds committed seeds with a manifest of minimum counts; ABI's holds only inputs a fuzzer or reviewer found, because its seeds are generated in memory.
- Public API changes need matching updates to `README.md`, the area guides and `docs/datatypes-agent-context.md`. That file was generated once from the assembly and is now edited by hand: change the signature and its description together.

## Versions and releases

- A release is a published GitHub release tagged `v<version>`. `publish.yml` takes the package version from the tag and pushes to NuGet.org by Trusted Publishing.
- Keep `<Version>` in `EccentricWare.Web3.DataTypes.csproj` equal to the version you intend to tag. `AssemblyVersion` stays at `2.0`.
- Each package ships debug symbols as a `.snupkg` with Source Link. The publish job fails if no symbol package was produced.
- Do not tag, release or publish unless the maintainer asks.
