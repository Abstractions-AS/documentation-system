# Changelog

What changes for the people who use the packages: what you can do now, what behaves differently, and what to change.

## Unreleased

## 1.1.1 (2026-12-07)

### Added

- **A readable label for an example's setting**: `[DisplayName("…")]` (System.ComponentModel) on a parameter of an example labels its control in the
  settings bar, in place of the parameter's name (`ExampleSetting.DisplayName`).

## 1.1.0 (2026-12-07)

### To adopt

- **Does a library have components meant for a static page?** Put their examples on a page with `render: static`, as the skill
  (`abstractions-documentation`, "Live examples") says.

### Added

- **Static pages** (`proposals/released/static-pages.md`): a page with `render: static` in its front matter, or a Razor page of the documentation with .NET's
  `[ExcludeFromInteractiveRouting]`, is rendered without a render mode, whatever the navbar's render mode says, for components meant for a static page
  (a form that the browser posts, a chart rendered on the server). The navbar's render mode shows Static, disabled. The examples' tabs, the coloring of
  the code, the `#` links of the headings and "On this page" work without .NET, through the documentation's script, which Blazor loads by itself
  (`Abstractions.Documentation.lib.module.js`); the settings bar is left out, and an example shows its parameters' initial values. Coming to a static
  page from an interactive one loads it anew; leaving it, enhanced navigation brings the next page in. `DocumentationEntry.IsStatic` says which pages
  are, and `DocumentationRendering.PageAsync` gives them no render mode.
- **The browser checks of a static page** (`Abstractions.Documentation.Checks`): `static.page` and `static.navigation`, on a site that has one, which
  the checks find (or `--static-page` with `--to-static-page`).

### Changed

- **`Example` and `MarkdownDocument` read `RendererInfo`**, to know a static page. A bUnit test that renders them sets it:
  `context.Renderer.SetRendererInfo(new RendererInfo("Server", isInteractive: true))`.

## 1.0.1 (2026-12-06)

### Fixed

- **A static page of a site renders in the frame** (a page without a render mode, as one with `[ExcludeFromInteractiveRouting]` where the
  site's `App.razor` gives it none): it failed in the frame's layout and in the documentation's pages, with "The registered callback
  PersistProperty must be associated with a component or define an explicit render mode type during registration", as they persisted the menu
  and the page for the browser with `[PersistentState]`, which needs a render mode. They persist them only for a page that has one now. A site
  that wants a static page gives it no render mode in `App.razor`: `HttpContext.AcceptsInteractiveRouting() ? <its render mode> : null`.

## 1.0.0 (2026-12-05)

The first version: `Abstractions.Documentation.Packaging` on the public Abstractions feed, and `Abstractions.Documentation` and
`Abstractions.Documentation.Host` on the internal Abstractions feed. What they do is in the guide of the documentation system (`docs/guide`) and in the
pages of documentation sites (`docs/sites`).

### To adopt

What a library can now declare, which nothing asks for: a build and tests that pass do not say that a library uses it. Answer each question for your
library, and go through the checklist of the skill (`abstractions-documentation`, "Updating Packaging") after every update. This changelog comes with
the skill, as `references/changelog.md`, so an agent finds it in `.claude/skills` after an update.

- **Where are the packages published?** Declare each place in `Distributions` (`NuGetFeed`, `NuGetOrg`, `VisualStudioMarketplace`, `DockerHub`, `Npm`).
- **Does a place have only some channels?** Set `From`, as `with { From = ReleaseChannel.Stable }` for nuget.org when only `main` publishes there.
- **Does a feed need credentials?** Set `with { IsPublic = false }` on it.
- **Is there an extension on the Visual Studio Marketplace?** Give its name there: `VisualStudioMarketplace(itemName, "Its name")`.
- **Is there a public mirror on GitHub, with issues?** Set `AbstractionsGitHubUrl` in the repository, or add `DocumentationRepository.GitHub(url) with
  { From = ReleaseChannel.Stable }`; the url is the root of the repository.
- **Is the repository in Azure DevOps right?** The build finds it with SourceLink; declare it with `DocumentationRepository.AzureDevOps` only when it is
  another one.
- **Do the library's tests review what it declares?** Add `Assert.IsEmpty(DocumentationLibraryReview.Of(MyDocumentation.Library))`.

### Added

- **The name of an extension on the Visual Studio Marketplace** (`Abstractions.Documentation.Packaging`):
  `DocumentationDistribution.VisualStudioMarketplace(itemName, name)`, which a site shows for it, as `Abstractions Sass Compiler`; without it, the item
  name without the publisher (`DocumentationDistribution.NameOf`, `ItemNames`).
- **A review of what a library declares** (`Abstractions.Documentation.Packaging`): `DocumentationLibraryReview.Of(library)` finds what it probably lacks
  or declares wrongly (packages without a place to get them, nuget.org with every channel, a repository's folder in place of its root), as
  `DocumentationLibraryFinding`s with a code, for a test of the library to assert that there are none.
- **Where a library is published and kept, on its pages** (`proposals/released/library-places.md`): badges below the title of its first page, and of each package's
  page, one for each place (nuget.org, a NuGet feed, the Visual Studio Marketplace, Docker Hub, npm, GitHub, Azure DevOps), in its brand's color, with the
  versions that can be installed there; and a section "Packages and source", on the page of its packages, or at the end of its first page, with a table of
  where it is published (the channels, the versions) and of its repositories (the source, the documentation and the issues). A private repository is shown
  everywhere, with a lock and "Sign-in required"; a private feed only on a site that is not public-only. The boxes of the libraries show their public places
  as small icons, in place of a line of links.
- **`DocumentationDistribution.IsPublic`**, `false` for a feed that needs credentials, which a public-only site leaves out.
- **`DocumentationRepository.HasIssues`** and `IssuesUrl`: a repository on GitHub takes issues, unless it is set.
- **The repository of the source of every library**: the build of a documentation library (`Abstractions.Documentation.Packaging`) writes the address
  that SourceLink finds into its assembly (`DocumentationSourceUrl`), and the library has it as its repository in Azure DevOps when it declares none there.
- **The latest release beside the prerelease, on a prerelease site**: `DocumentationSiteOptions.StableVersions`, the released version of each library by
  the name of its assembly, which a site's build finds.

- **The browser checks of the frame, as a dotnet tool** (`Abstractions.Documentation.Checks`, on the internal Abstractions feed): `documentation-checks
  --url <site>` or `--project <host>` checks a site in a browser, the navbar's options and switches, dark mode, prerendering and the render modes. It
  finds what the site offers in its pages (a page with examples, one without, the switches' stylesheets with and without a dark theme), runs the checks
  that apply, and says which it skipped and why. It drives the machine's Edge, or else Playwright's Chromium, which it installs.
- **The version of each library** (`Abstractions.Documentation.Packaging` and `Abstractions.Documentation.Host`): `DocumentationLibrary.Version`, the
  version of the documentation package, which its build writes into the assembly, and `IsPrerelease`. A site shows it as a tag beside the library's name,
  in its box and in the menu, in a warning color for a prerelease. Set `Version` to `null` for a library without a version of its own.
- **The catalog of a site's libraries** (`Abstractions.Documentation.Host`): `DocumentationCatalog.Markdown` and `DocumentationCatalog.LlmsTxt` write the
  libraries of a site by group, each with its summary, documentation, version, packages and tags, for a site to serve at `/catalog.md` and `/llms.txt`;
  `DocumentationSiteOptions.SiteUrl` is the site's own address. And `DocumentationLibrary.Packages` (`Abstractions.Documentation.Packaging`), the packages a
  library documents: by default those whose README is a page of its sections, `packages/<package id>.md`.
- **Where a library's product is published, and its repositories** (`Abstractions.Documentation.Packaging` and `Abstractions.Documentation.Host`):
  `DocumentationLibrary.Distributions`, each a `DocumentationDistribution` (`NuGetOrg`, `NuGetFeed`, `VisualStudioMarketplace`, `DockerHub`, `Npm` or
  `Other`), and `DocumentationLibrary.Repositories`, each a `DocumentationRepository` (`GitHub`, public, or `AzureDevOps`, private), with the first
  `ReleaseChannel` whose versions they have (`From`). A site shows where to get the version it documents in the library's box, and the catalog lists the
  places with their packages and the source of a NuGet feed, and the repositories; `DocumentationSiteOptions.PublicOnly` and the catalog's `publicOnly`
  leave out the private repositories. `GitHubUrl` is obsolete: use `Repositories`, with `DocumentationRepository.GitHub(url) with { From =
  ReleaseChannel.Stable }` for a mirror of each release.
- **The repository's brand and GitHub mirror** (`Abstractions.Documentation.Packaging`): the build of a library writes `AbstractionsBrand` and
  `AbstractionsGitHubUrl`, MSBuild properties of the repository, into its assembly, and `DocumentationLibrary.Brand` and `Repositories` take them unless
  they are set.

### Changed

- **The pages are rendered with Markdown 3.1**, whose viewer treats Markdown as untrusted by default; the frame's viewers trust the libraries' pages and the
  sites' groups and tags (`MarkdownTrust.Trusted`), so their comments, the `target` of their external links and the ids of their headings are as
  before. Nothing changes for a library or a site.
- **A `DocumentationRepository` is public unless it is set**, as a distribution is, also when it is made with the record's constructor;
  `DocumentationRepository.AzureDevOps(url)` is private, as before. No documentation package made one with the constructor.
- **`DocumentationSiteOptions.StableVersions` can not be replaced**, only filled (`options.StableVersions[assembly] = version`), as `LibraryGroups`
  and `SwitchDefaults`: set to `null`, it made `AddDocumentationHost` throw.
- **`DocumentationCatalog.Markdown` and `LlmsTxt` take a `DocumentationCatalogOptions`** (`Title`, `Summary`, `PublicOnly`, `StableVersions`), or
  none, in place of four optional parameters, so that a new setting does not change their signatures. **What to change**: a site passes
  `new DocumentationCatalogOptions { Title = …, PublicOnly = … }`; `StableVersions`, the latest releases by assembly, as `DocumentationSiteOptions` has
  them, lists where the latest release is on a prerelease site.
- **`DocumentationLibrary.GitHubUrl` is hidden from IntelliSense** (`EditorBrowsable(Never)`), besides obsolete: use `Repositories`. It stays, as
  documentation packages compiled before `Repositories` set it, and the sites load them (a site that loads one would not start without it), so it can go
  only in a major version.
- **What only the frame uses is no longer public**, so that 1.x keeps only what a library or a site uses: the places (`DocumentationPlaces`,
  `PlaceIcons`, `DocumentationAudience`), `DocumentationSwitches`, the helpers of text and rendering (`SharedStarts`, `MenuTitles`, `TitleBreaks`,
  `PageSummary`, `HtmlFormatter`, `MarkdownPart`, `DocumentationInterop`, `EmbeddedResources`), and members that only the frame or its tests called
  (`DocumentationLibrary.CurrentDistributions` and `CurrentDistributionsFor`, `ReleaseChannels.Of`, `DocumentationNavigation.UseEntries` and
  `GetEntriesAsync`, `ExampleSettings.ChoicesOf`, `KindOf` and `OptionsOf`, `PageOutline.ForPage`, `IsShown` and `PackageTitle`,
  `DocumentationVocabulary.Parse`, `MarkdownPageSource.UrlOf`, `PageNavigation.IsIndexName` and `Remove`, `MarkdownDocument.Split`). The components that
  only the frame places (the navbar, the menu, the trail, the badges, "Packages and source", the outline, the overviews, the settings of an example, the
  boxes of the libraries) are hidden from IntelliSense (`EditorBrowsable(Never)`), as a Razor component can not be internal, and are not part of the API.
  No library or site of ours used any of them.
- **The skill says that a repository of Blazor components has a documentation site of its own**, in `site/`, where its examples run and a change is
  tried, as the conventions now say (`abstractions-conventions-blazor`); it said it could have one, so a repository got its library and no site.
- **The menu shortens the titles of a list that share a long start**, as the ids of packages: `Herreruud.Framework.AspNetCore.Components.Bulma.Dialog`
  is `…Bulma.Dialog`, with the full title as its tooltip and its name for a screen reader (where at least two titles share at least three parts before
  their dots), and the menu is no wider than 18rem: a long title broke in the middle of a word, or made the menu wide.
- **A page without a summary in its front matter has its first paragraph as its summary**, as a package's README, which has no front matter: the boxes of
  an overview show what each package is for, not its name alone. A title that is the id of a package breaks after its dots in a box.
- **The outline of a package's README starts with "The package"** ("On this page"), not with the id of the package, which is long, and the page's title.
- **`DocumentationSiteOptions.PublicOnly` leaves out only the private feeds**: a private repository is shown on every site, as needing a sign-in.
- **"Packages and source" is easier to read**: what a place has, and its version, are in columns that fit their tags, and the place takes the rest; the
  packages of a place, where the places have different ones, are tags below its name (shortened where they share a long start, as in the menu, with the
  full id as the tooltip), each linked to its page there, or on a feed to its page on the site, in place of a column of ids that broke at their dots;
  "Sign-in required" is the first of what a private place has, with a lock after its name; a place without the documented version shows a dash, whose
  tooltip says so; and the tags follow the dark theme.
- **A site of one library shows no version in its menu**: it is built with its library, whose version is the site's own (a local one, as `2.6.65534`).
  The sites of several libraries show the version of each documentation package, as before.
- **`Abstractions.Documentation.Packaging` requires `Abstractions.AgentSkills.Targets` 1.0.0**, the stable copy step, which `Abstractions.Conventions`
  requires from 1.0.0-rc.1 on (NU1605 otherwise), and keeps that minimum through 1.x. **What to change**: a repository that references the step itself
  raises it to `1.0.0`.

- **The copy step of the agent skills is a package** (`Abstractions.Documentation.Packaging`): Packaging depends on `Abstractions.AgentSkills.Targets`,
  the step that copies the skills of a project's packages into its repository, instead of carrying a copy of it, so a documentation library gets that
  package with it. Nothing changes for a library: `AbstractionsAgentSkills` copies the skill `abstractions-documentation` into `.claude/skills` as before.
  Restore `Abstractions.AgentSkills.Targets` from where Packaging comes from (the public Abstractions feed, and nuget.org once both are there).

### Fixed

- **No false ABSSKILL001 for the same version of a package from another NuGet cache** (`Abstractions.Documentation.Packaging`): it depends on
  `Abstractions.AgentSkills.Targets` 1.0.2, not 1.0.0, the copy step with the fix.
- **No warning when the skill is copied from the sources** (`Abstractions.Documentation.Packaging`, in a repository that builds a documentation library
  from the sources of the frame): only the library that `AbstractionsDocumentationLibrary` names copies it, not every one, which in a parallel build
  copied the same files at once and retried (MSB3026).
- **"Packages and source" in dark mode**: the versions of the releases are the place's color darkened, with its tint as the text, the icons of the places
  are their colors lightened, so that GitHub's and a feed's dark grey show, and what a repository has (Source, Documentation, Issues) takes Bulma's dark
  shade of info; they were made for a light page, and glared or did not show on a dark one.
- **Dark mode no longer vanishes unexplained**: with a stylesheet that has no dark theme (as Bulma 0.9.4's), the navbar shows a greyed moon in place of
  the toggle, whose tooltip says what dark mode needs, from the options of the library's switches (as "Dark mode needs Bulma 1.0"); the toggle was hidden,
  and a reader who had chosen dark mode did not know why the page was light. The choice is kept, and holds again with a stylesheet that has a dark theme.
- **A long title in the menu breaks between its parts**, after a dot (`…Logging.` and `FrameworkIntegration` on two lines), not in the middle of a word.
- **The headings of a live example get no `#` link**: the link that a section's heading shows on hover was added to the headings that an example
  renders too (as a Markdown viewer's), which are not sections of the page, and into the markup of a running component, which is Blazor's.
- **The browser checks pass on a site whose front page has the navbar's options**, as a site whose only library has switches, where every page has
  them: `navigation.reload-between-kinds` expected the front page to have none, and failed. It is skipped there, with the reason, and
  `navigation.same-kind`, two pages with options that do not load anew, is a check of its own, which runs on every site with examples.
- **The catalog lists where the latest release is, on a prerelease site** (`catalog.md`, `llms.txt`): a place that has it and not the documented version
  (as an image published from the release candidates on, for a library in preview) is listed with the release's version, as the badges show it, when
  the site passes its stable versions (`stableVersions` of `DocumentationCatalog.Markdown` and `LlmsTxt`). And a public-only site's catalog leaves out
  the private feeds, as its pages do.
- **The repository that SourceLink finds keeps its address escaped**: a project or repository in Azure DevOps whose name has spaces (`Sass Compiler`)
  was linked with the spaces, and the link broke at the first one.
- **`DocumentationDistribution.VisualStudioMarketplace` is from the stable versions on** (`From = ReleaseChannel.Stable`), as the Marketplace has no
  prereleases: a site of a prerelease said that the Marketplace had it.
- **`Abstractions.Documentation.Packaging` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.13 or later**, the version where the copy step last
  changed, not the newest at its build: a repository that references the copy step itself at that version no longer gets NU1605 in a project that also
  uses Packaging.
