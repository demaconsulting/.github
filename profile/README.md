# ![Tool Families: Open .NET tool families for quality software][hero]

[hero]: https://raw.githubusercontent.com/demaconsulting/.github/main/docs/images/hero.png

DEMA Consulting builds open-source .NET tools, libraries, and applications that automate the quality and compliance
work around software development: build notes, review evidence, requirements tracking, quality reports, and diagrams.
Together they put our [Continuous Compliance](https://github.com/demaconsulting/ContinuousCompliance) approach into
practice, where every CI run produces evidence that the software meets its requirements.

The families below list each project once, in its main family. A card can also show projects from other families.
The **NuGet** badges show the latest stable release, or the latest preview in orange while a project is in beta.

**Getting started:** begin a new project from
[TemplateDotNetTool](https://github.com/demaconsulting/TemplateDotNetTool) or
[TemplateDotNetLibrary](https://github.com/demaconsulting/TemplateDotNetLibrary), read the approach in
[ContinuousCompliance](https://github.com/demaconsulting/ContinuousCompliance), and share agent standards through
[Agents](https://github.com/demaconsulting/Agents). Find every package with `dotnet tool search DemaConsulting` or on
the [DemaConsulting NuGet profile](https://www.nuget.org/profiles/DemaConsulting).

---

<!-- Continuous Compliance -->

![Continuous Compliance: turn every CI run into evidence: lint, test, analyze, trace, review, and release](https://raw.githubusercontent.com/demaconsulting/.github/main/docs/images/group-continuous-compliance.png)

Software that is built to be trusted needs proof, and proof collected by hand at the end of a project is slow and easy
to get wrong. These tools collect it automatically during every CI run, from test results and code analysis to
requirements traceability, review evidence, and build notes. Reach for them when you must show, not just claim, that
each release met its requirements.

| Project | What it does | Kind | Package |
|---------|--------------|------|---------|
| [ReqStream](https://github.com/demaconsulting/ReqStream) | Requirements traced to test results | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.ReqStream?style=plastic)](https://www.nuget.org/packages/DemaConsulting.ReqStream) |
| [ReviewMark](https://github.com/demaconsulting/ReviewMark) | File-review evidence tracked by SHA256 hash | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.ReviewMark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.ReviewMark) |
| [ReviewCenter](https://github.com/demaconsulting/ReviewCenter) | Web-based code review for regulated projects | App | [![App](https://img.shields.io/badge/app-source-007ec6?style=plastic)](https://github.com/demaconsulting/ReviewCenter) |
| [BuildMark](https://github.com/demaconsulting/BuildMark) | Markdown build notes from GitHub or Azure DevOps | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.BuildMark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.BuildMark) |
| [VersionMark](https://github.com/demaconsulting/VersionMark) | Tool versions captured from CI/CD jobs | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.VersionMark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.VersionMark) |
| [SarifMark](https://github.com/demaconsulting/SarifMark) | Markdown reports from SARIF analysis results | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.SarifMark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.SarifMark) |
| [SonarMark](https://github.com/demaconsulting/SonarMark) | Code quality reports from SonarQube or SonarCloud | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.SonarMark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.SonarMark) |
| [FileAssert](https://github.com/demaconsulting/FileAssert) | File content checks from a YAML test suite | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.FileAssert?style=plastic)](https://www.nuget.org/packages/DemaConsulting.FileAssert) |
| [VHDLTest](https://github.com/demaconsulting/VHDLTest) | VHDL test bench runner with TRX or JUnit results | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.VHDLTest?style=plastic)](https://www.nuget.org/packages/DemaConsulting.VHDLTest) |
| [SpdxTool](https://github.com/demaconsulting/SpdxTool) | SPDX SBOM editing from the CLI or MSBuild | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.SpdxTool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.SpdxTool) |
| [SpdxWorkflows](https://github.com/demaconsulting/SpdxWorkflows) | Standard SpdxTool workflows that add build tools to SPDX SBOMs | Workflows | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.SpdxWorkflows?style=plastic)](https://www.nuget.org/packages/DemaConsulting.SpdxWorkflows) |

Also in this family: [ApiMark](https://github.com/demaconsulting/ApiMark),
[SysML2Tools](https://github.com/demaconsulting/SysML2Tools), and the linters
[LintMark](https://github.com/demaconsulting/LintMark), [TextLint](https://github.com/demaconsulting/TextLint),
[YamlLint](https://github.com/demaconsulting/YamlLint), and [Ste100Mark](https://github.com/demaconsulting/Ste100Mark).
Every tool self-validates through [TestResults](https://github.com/demaconsulting/TestResults).

---

<!-- Documentation -->

![Documentation: lint prose, spelling, and YAML, extract documents, and generate dictionaries and API docs](https://raw.githubusercontent.com/demaconsulting/.github/main/docs/images/group-documentation.png)

Documentation drifts when nothing checks it. These tools check and generate the text around your code: Markdown
style, spelling, YAML, Simplified Technical English, glossaries, API references, and documents converted to Markdown.
Reach for them when documentation must stay correct as the code changes.

| Project | What it does | Kind | Package |
|---------|--------------|------|---------|
| [LintMark](https://github.com/demaconsulting/LintMark) | Markdown linting and formatting | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.LintMark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.LintMark) |
| [TextLint](https://github.com/demaconsulting/TextLint) | A spell checker for Markdown and source code | Tool + library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.TextLint.Tool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.TextLint.Tool) |
| [YamlLint](https://github.com/demaconsulting/YamlLint) | YAML linting and fixing for .NET | Tool + library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.YamlLint.Tool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.YamlLint.Tool) |
| [Ste100Mark](https://github.com/demaconsulting/Ste100Mark) | An ASD-STE100 prose linter for Markdown documents | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.Ste100Mark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.Ste100Mark) |
| [DictionaryMark](https://github.com/demaconsulting/DictionaryMark) | Markdown glossaries from YAML dictionary files | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.DictionaryMark?style=plastic)](https://www.nuget.org/packages/DemaConsulting.DictionaryMark) |
| [ApiMark](https://github.com/demaconsulting/ApiMark) | Markdown API reference from .NET, C++ and VHDL | Tool + MSBuild | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.ApiMark.Tool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.ApiMark.Tool) |
| [DocDown](https://github.com/demaconsulting/DocDown) | PDF and Office documents as Markdown | Tool + library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.DocDown.Tool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.DocDown.Tool) |

---

<!-- Architecture & Diagrams -->

![Architecture & Diagrams: draw, lay out, and render diagrams, from SysML v2 models to the canvas](https://raw.githubusercontent.com/demaconsulting/.github/main/docs/images/group-architecture-diagrams.png)

Diagrams drawn by hand go stale as the design changes. These projects keep the architecture in a model and draw the
pictures from it, on a pure .NET drawing stack that you can also use on its own. Reach for them when you want diagrams
generated from models instead of drawn by hand.

| Project | What it does | Kind | Package |
|---------|--------------|------|---------|
| [SysML2Tools](https://github.com/demaconsulting/SysML2Tools) | SysML v2 parsing, linting, and diagram rendering for .NET | Tool + library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.SysML2Tools.Tool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.SysML2Tools.Tool) |
| [SysML2Workbench](https://github.com/demaconsulting/SysML2Workbench) | Cross-platform desktop viewer and IDE for SysML v2 models | App | [![Release](https://img.shields.io/github/v/release/demaconsulting/SysML2Workbench?style=plastic&include_prereleases)](https://github.com/demaconsulting/SysML2Workbench/releases) |
| [CanvasNet](https://github.com/demaconsulting/CanvasNet) | Canvas rendering for .NET: SVG, PDF, Office, charts, and diagrams to pixels | Library + tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.CanvasNet?style=plastic)](https://www.nuget.org/packages/DemaConsulting.CanvasNet) |
| [Rendering](https://github.com/demaconsulting/Rendering) | Diagram layout for .NET to SVG, PNG, or JPEG | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.Rendering?style=plastic)](https://www.nuget.org/packages/DemaConsulting.Rendering) |
| [Plexus](https://github.com/demaconsulting/Plexus) | A block diagram editor and model for .NET | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.Plexus?style=plastic)](https://www.nuget.org/packages/DemaConsulting.Plexus) |
| [CanvasPilot](https://github.com/demaconsulting/CanvasPilot) | AI-assisted drawing creation with CanvasNet | App (Windows) | [![Release](https://img.shields.io/github/v/release/demaconsulting/CanvasPilot?style=plastic&include_prereleases)](https://github.com/demaconsulting/CanvasPilot/releases) |

---

<!-- AI -->

![AI: provider-neutral libraries for AI agents, plus the apps and shared definitions around them](https://raw.githubusercontent.com/demaconsulting/.github/main/docs/images/group-ai.png)

AI agents need tools they can trust and instructions they can share. These projects give an agent safe tools,
eyes, a voice, and language analysis, and keep agent definitions versioned across repositories. Reach for them when
you are building an agent or standardizing how agents work in your repositories.

| Project | What it does | Kind | Package |
|---------|--------------|------|---------|
| [AgentKit](https://github.com/demaconsulting/AgentKit) | Safe agent tools for .NET | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.AgentKit.Core?style=plastic)](https://www.nuget.org/packages/DemaConsulting.AgentKit.Core) |
| [AgentVision](https://github.com/demaconsulting/AgentVision) | Low-latency webcam capture for AI agents | Tool + library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.AgentVision.Tool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.AgentVision.Tool) |
| [AgentControl](https://github.com/demaconsulting/AgentControl) | Versioned agent folders synced into each repo | App (Windows) | [![Release](https://img.shields.io/github/v/release/demaconsulting/AgentControl?style=plastic&include_prereleases)](https://github.com/demaconsulting/AgentControl/releases) |
| [Agents](https://github.com/demaconsulting/Agents) | Shared agent definitions and coding standards | Definitions | [![Agents](https://img.shields.io/badge/agents-definitions-007ec6?style=plastic)](https://github.com/demaconsulting/Agents) |
| [Speech](https://github.com/demaconsulting/Speech) | Local offline speech-to-text and text-to-speech for .NET | Library + tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.Speech?style=plastic)](https://www.nuget.org/packages/DemaConsulting.Speech) |
| [PartOfSpeech](https://github.com/demaconsulting/PartOfSpeech) | A part-of-speech tagger for English text | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.PartOfSpeech?style=plastic)](https://www.nuget.org/packages/DemaConsulting.PartOfSpeech) |

Also in this family: [CanvasPilot](https://github.com/demaconsulting/CanvasPilot) and
[DocDown](https://github.com/demaconsulting/DocDown).

---

<!-- Libraries -->

![Libraries: NuGet libraries to build into your own tools and applications](https://raw.githubusercontent.com/demaconsulting/.github/main/docs/images/group-libraries.png)

These NuGet libraries are the building blocks behind many of the tools above, and you can use them in your own
software. A card with two dots shows a project that also ships as a dotnet tool.

| Project | What it does | Kind | Package |
|---------|--------------|------|---------|
| [TestResults](https://github.com/demaconsulting/TestResults) | TRX and JUnit results for .NET code | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.TestResults?style=plastic)](https://www.nuget.org/packages/DemaConsulting.TestResults) |
| [SpdxModel](https://github.com/demaconsulting/SpdxModel) | SPDX SBOMs as a .NET object model | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.SpdxModel?style=plastic)](https://www.nuget.org/packages/DemaConsulting.SpdxModel) |
| [NuGetCaching](https://github.com/demaconsulting/NuGetCaching) | NuGet package caching and version lookup | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.NuGet.Caching?style=plastic)](https://www.nuget.org/packages/DemaConsulting.NuGet.Caching) |
| [FileScope](https://github.com/demaconsulting/FileScope) | Safe, consistent file and path access for .NET | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.FileScope?style=plastic)](https://www.nuget.org/packages/DemaConsulting.FileScope) |
| [HelpCards](https://github.com/demaconsulting/HelpCards) | Markdown help cards for people and agents | Library | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.HelpCards?style=plastic)](https://www.nuget.org/packages/DemaConsulting.HelpCards) |

Also in this family: [CanvasNet](https://github.com/demaconsulting/CanvasNet),
[Rendering](https://github.com/demaconsulting/Rendering), [Plexus](https://github.com/demaconsulting/Plexus),
[SysML2Tools](https://github.com/demaconsulting/SysML2Tools), [DocDown](https://github.com/demaconsulting/DocDown),
[AgentKit](https://github.com/demaconsulting/AgentKit), [Speech](https://github.com/demaconsulting/Speech), and
[PartOfSpeech](https://github.com/demaconsulting/PartOfSpeech).

---

<!-- Utilities -->

![Utilities: build utilities, and native tools packaged as .NET tools](https://raw.githubusercontent.com/demaconsulting/.github/main/docs/images/group-utilities.png)

Builds are only as repeatable as the tools and packages they pull in. These utilities cache and install NuGet
packages predictably and wrap native programs as .NET tools, so a tool manifest can pin and restore every version
a build uses.

| Project | What it does | Kind | Package |
|---------|--------------|------|---------|
| [NuGetCacheTool](https://github.com/demaconsulting/NuGetCacheTool) | NuGet packages cached in the global packages folder | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.NuGet.CacheTool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.NuGet.CacheTool) |
| [NuGetInstaller](https://github.com/demaconsulting/NuGetInstaller) | NuGet package installer for packages.config | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.NuGetInstaller?style=plastic)](https://www.nuget.org/packages/DemaConsulting.NuGetInstaller) |
| [DotnetToolWrapper](https://github.com/demaconsulting/DotnetToolWrapper) | Run native applications as .NET tools | Wrapper | [![Release](https://img.shields.io/github/v/release/demaconsulting/DotnetToolWrapper?style=plastic)](https://github.com/demaconsulting/DotnetToolWrapper/releases) |

**Repackaged as .NET tools**, so several versions can be installed side by side and pinned in a tool manifest:

| Project | What it does | Kind | Package |
|---------|--------------|------|---------|
| [PandocTool](https://github.com/demaconsulting/PandocTool) | The Pandoc universal document converter | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.PandocTool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.PandocTool) |
| [WeasyprintTool](https://github.com/demaconsulting/WeasyprintTool) | The WeasyPrint HTML-to-PDF document factory | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.WeasyprintTool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.WeasyprintTool) |
| [DoxygenTool](https://github.com/demaconsulting/DoxygenTool) | The Doxygen documentation generator | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.DoxygenTool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.DoxygenTool) |
| [VSWhereTool](https://github.com/demaconsulting/VSWhereTool) | Microsoft's vswhere Visual Studio locator | Tool | [![NuGet](https://img.shields.io/nuget/v/DemaConsulting.VSWhereTool?style=plastic)](https://www.nuget.org/packages/DemaConsulting.VSWhereTool) |

---

## Getting Help

Open an issue in the relevant repository. Please report security vulnerabilities privately through the repository's
**Security** tab.

Browse the [full list of repositories](https://github.com/orgs/demaconsulting/repositories) for more.

---

DEMA Consulting is a trade name (DBA) of Malcolm Nixon, New Hampshire, USA.
