# The documentation library

A documentation library is a project that makes a product's pages a package that a documentation site shows. It references
`Abstractions.Documentation.Packaging` (what a library declares, and the build that embeds the pages), and nothing of the site: the site registers
the library with `Abstractions.Documentation`.

## The project

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <!-- the folder of the Markdown pages, with their images; without it, the build does nothing with pages -->
    <DocumentationPagesFolder>..\..\docs\</DocumentationPagesFolder>
  </PropertyGroup>

  <ItemGroup>
    <SupportedPlatform Include="browser" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Abstractions.Documentation.Packaging" />
  </ItemGroup>

</Project>
```

- The Razor SDK makes the images of the pages static web assets of the library, and compiles the live examples. A library without images or
  examples can use `Microsoft.NET.Sdk`.
- The library is used in Blazor WebAssembly too, so it only uses what the browser supports.
- The library is a package of its own, published with each release of the product, with the same version, to the feed that the documentation site
  installs it from, not to the product's feed. Only this project references `Abstractions.Documentation.Packaging`: the product's packages do not,
  so the people who use the product never get it.
- Reference it as an ordinary package, not with `PrivateAssets="all"`: the library's assembly is made of its types, so a site that installs the
  library needs them too. Its build steps (the pages, the navigation, the code blocks) run only in the project that references it directly.

The properties of the build:

| Property | What it does | Default |
| --- | --- | --- |
| `DocumentationPagesFolder` | The folder of the Markdown pages and their images. The pages are embedded, and the images copied to `wwwroot/pages`. | none: nothing is done |
| `DocumentationExamplesFolder` | The folder of the live examples, `.razor` files, which are embedded too. | `Examples` in the project |
| `DocumentationUpdateExampleCodeBlocks` | `false` stops writing the code blocks of the examples into the pages. | on, in Debug, not on a build server |
| `DocumentationUpdateNavigation` | `false` stops writing the navigation into the pages. | on, in Debug, not on a build server |
| `DocumentationNavigationRoots` | The folders whose pages have navigation, separated by `;`, by their paths in the pages folder. | every page |
| `DocumentationNavigationTop` | The page that every way down starts at, as `README.md`. | none |

Add `wwwroot/pages/` of the library to `.gitignore`: the build writes it.

## Declaring the library

A static class declares the library, its sections and their categories, with the namespaces `Abstractions.Documentation` and
`Abstractions.Documentation.Navigation`:

```csharp
public static class ReportsDocumentation
{
    public static DocumentationSection Guide { get; } = new("reports", "Reports", "/reports", 10, [],
        Folder: "guide",
        Summary: "Export the data of your app to Excel and PDF.");

    public static DocumentationLibrary Library { get; } = new("reports", "Reports", [Guide],
        "Export the data of your app to Excel and PDF.",
        typeof(ReportsDocumentation).Assembly)
    {
        Group = "Libraries",
        Tags = ["Excel", "PDF"],
    };
}
```

- `DocumentationLibrary(key, title, sections, summary, assembly)`: `key` is unique on the site and is part of the address that WebAssembly reads
  the pages from; `assembly` is the library's own, which has the embedded pages, the examples and the images (`null` only for a library that has
  none of them).
- `DocumentationSection(Key, Title, BaseUrl, Order, Categories, Folder, Summary)`: `BaseUrl` is the section's address on the site (`/reports`),
  and must not clash with another library's. `Folder` is the folder of its pages within `DocumentationPagesFolder`; the section without a folder
  has the pages that are in no other section's folder. `Summary` is shown on the site's front page.
- `DocumentationCategory(Key, Title, Order, Summary)`: a folder of the section, by its name. A category shows in the menu when it has pages.
- The `order` and `summary` in the front matter of each section's and category's `index.md` are the same as declared here: the Markdown's
  navigation is built from the pages, and the site's from these. A test should compare them.
- `Group` and `Tags`, with `init`: the group that the library is in on the site, a product family or a kind of product (as `"Blazor components"`
  or `"Libraries"`), and its tags, across the groups (as `["Excel", "PDF"]`). Both are free text, which the site
  takes as keys (`DocumentationKeys.Of`: `Visual Studio` is `visual-studio`), with names, order and text from its own vocabulary. A group that the
  site's vocabulary does not have stops the site, so a new group is added to the site first; a new tag shows with the library's spelling until the
  site has it. Use the existing tags where they fit (`Excel`, not `XLSX`).
- `Brand`: the brand of the products, the first part of the library's package name (its assembly: `MyCompany.Reports.Documentation` is
  `MyCompany`) unless it is set. A site of one brand shows only the libraries of that brand, and knows no other: a link to a page of another
  brand's library is its text there. So link to another product's page only where the text reads well without the link too.
- `IsPublic`: `true` unless it is set; `false` for the documentation of internal packages, which a site on the internet and the front page of a
  GitHub organization leave out. Split a product's public and internal parts into two libraries for it.
- `Distributions`: where the product is published, and what is there, so that a site says where to get it and its catalog where each package is
  restored from: `DocumentationDistribution.NuGetOrg(ids…)`, `NuGetFeed(title, source, ids…)` (the source is the feed's service index),
  `VisualStudioMarketplace(itemName, name)` (its name there, which a site shows rather than the item name), `DockerHub(image)`, `Npm(names…)` or `Other(title, url, items…)`. `From` is the first `ReleaseChannel` whose
  versions are there (every version unless it is set, apart from the Marketplace, which has no prereleases: `Stable`). Set it for nuget.org, which a
  repository seldom publishes every channel to: `with { From = ReleaseChannel.Stable }` when only `main` publishes there, `ReleaseChannel.Preview` when
  the alphas and betas stay on a feed of the product's own. A feed that is not public, as an internal one, has `with { IsPublic = false }`, which a
  public-only site leaves out.
- `Repositories`: `DocumentationRepository.AzureDevOps(url)`, private, where the source is, and `DocumentationRepository.GitHub(url)`, public, as a
  mirror of each release, `with { From = ReleaseChannel.Stable }`, whose issues a site links to (`HasIssues`, `<url>/issues`). The url is the root of
  the repository, not a folder in it (`/tree/main/docs`), as the issues are below the root. A site leaves out a private one where it shows only what is
  public. The build finds the repository in Azure DevOps (SourceLink) and the GitHub mirror (`AbstractionsGitHubUrl`) when the library declares none
  there. `GitHubUrl` is obsolete: use `Repositories`.
- **Several libraries in one project**, as the packages of one repository (a main package and two small packages that it uses): declare a library for
  each, with the same assembly, and give every section of each a `Folder` of its own. A library whose sections all have folders has only their
  pages, and a link to a page in another library's folder goes to that library. A package with one page is a library with one section, whose
  folder has only an `index.md`.
- Optional, with `init`: `Switches` (dropdowns in the site's navbar while a page of the library is shown, as a version of a CSS framework, each a
  `DocumentationSwitch` with a cookie, a label, its options and a default; most libraries have none), `SettingTypes` (types of example settings, see
  below) and `PageEnd` (Markdown that the site adds at the end of a page, from its front matter, as a section that every page of a kind ends with).
- `UrlOf(path)` gives the site's address of a page by its path in the pages folder, without `.md`.

A Razor page of the library that is not Markdown gets into the menu with `[DocumentationPage(category, title, Order = …, Summary = …)]`; one
without the attribute is not in the menu.

## The site

The site (a host of its own, not the library) references `Abstractions.Documentation` and `Abstractions.Documentation.Host`, and registers the
library with `AddDocumentationLibrary` on the server and in WebAssembly; the server also maps the endpoint that WebAssembly reads a library's
pages from (`/_documentation/pages/{key}`). A repository of Blazor components has a site of its own, in `site/`, where its examples run and a change is
tried (the conventions' `abstractions-conventions-blazor`); every library, its or another's, is shown by the documentation sites that register it.

## Examples

A live example is a component in the library's examples folder, by category: `Examples/Forms/TextFields.razor` is `Forms/TextFields`. A page
shows it with `<!-- example: Forms/TextFields -->` on a line of its own, and the build writes its code below the marker. A marker that names a
missing example is a warning of the build.

- The example is a complete, small use of the component, in the style of an app: it is what a reader copies.
- Its other files, which its Code tab shows next to its own (as a modal that it opens), are named with `[ExampleFiles("Dialogs/RenameModal")]`.
- **Settings**: each `[Parameter]` property of the example becomes a control above its tabs, whose value the preview gets: a `bool` is a switch,
  an enum a dropdown, a `[Flags]` enum a checkbox per flag, a `bool?` a dropdown with None, a `string` a text field and an `int` a number field.
  Other types are left out, unless the library registers an `IExampleSettingType` for them in `SettingTypes`. The initial value of the property is
  the initial value of the setting; the control is labelled by the property's name, or by `[DisplayName("…")]` when the name does not read well, and
  `[Description("…")]` is its tooltip (both System.ComponentModel).
- `[ExampleChoices(...)]` gives a `string` or an `int` a few values as a dropdown instead of a field (`null` shows as None), and narrows an enum to
  the values that have an effect. Prefer it to a free field; the initial value is one of the choices.
- Name a setting after what it sets (`NavbarColor`, `IconSize`), not `Color` or `Size`, which would hide types of the same names in the example.

## Tests

The build writes the code blocks and the navigation only on a developer's machine, so the tests are what notices a page that was not built. The
library's tests (in the repository's test project) read the pages folder, and for each page compare:

```csharp
// the code blocks of the examples
var updated = ExampleMarkers.Update(text, name => ExampleMarkers.ReadSource(examplesFolder, name), missing);
Assert.IsEmpty(missing);
Assert.AreEqual(text, updated);

// the navigation, from all the pages of the folder
var pages = Directory.EnumerateFiles(pagesFolder, "*.md", SearchOption.AllDirectories)
    .ToDictionary(f => Path.GetRelativePath(pagesFolder, f).Replace('\\', '/'), File.ReadAllText);
Assert.AreEqual(pages[page], PageNavigation.Update(pages)[page]);
```

`ExampleMarkers` and `PageNavigation` are in `Abstractions.Documentation.Content`. A test also compares the front matter of the index pages with the
declared sections and categories, and that every example compiles to a component whose source is embedded.

And a test reviews what the library declares, for what it probably lacks or declares wrongly (no place to get its packages, nuget.org with every
channel, a repository's folder in place of its root), so that a check that a later version of the package adds reaches the library as a failing test:

```csharp
Assert.IsEmpty(DocumentationLibraryReview.Of(MyDocumentation.Library));
```

A finding that the library has a reason for is left out by its code (`DocumentationLibraryFinding.Code`, as `DocumentationLibraryReview.NuGetOrgFromAlpha`),
with the reason in a comment.

## Updating Packaging

A new version of `Abstractions.Documentation.Packaging` can add what a library declares, and every property is optional: a build and tests that pass
do not say that the library is up to date. After an update:

1. Read the section "To adopt" of each version since the one the library had in the package's changelog, `changelog.md` next to this file (the
   package puts it into the skill, so it is that of the version you have; it is not in the skill's sources), and answer its questions for the library. During the
   prereleases of a version, its section is one, which grows with each prerelease.
2. Go through the checklist below for the whole library, not only for what changed.
3. Run the library's tests, with the review of what it declares (`DocumentationLibraryReview`, above).

The checklist, a question for each property of `DocumentationLibrary`:

- `Summary`, `Group`, `Tags`: does the library say what it is for, and is it in the group and with the tags of the site's vocabulary?
- `Brand`, `IsPublic`: is the first part of the assembly's name the brand (or `AbstractionsBrand`)? Is the documentation of internal packages marked?
- `Packages`: are the packages it documents its pages `packages/<id>.md`, or set?
- `Distributions`: is every place its packages, extension or image are published to declared? Does each have every channel (`From`)? Does a feed
  need credentials (`IsPublic = false`)?
- `Repositories`: is the repository of the source in Azure DevOps found (the build's SourceLink) or declared? Is there a public mirror on GitHub, with
  issues? Is each url the root of its repository?
- `Url`, `Switches`, `SettingTypes`, `PageEnd`: does a library without a default section set its address, and does it need switches, types of settings
  or an end of its pages?

## The agent skill

`Abstractions.Documentation.Packaging` carries this skill. A project that references the package gets it in `.claude/skills` or `.agents/skills`
when it sets `AbstractionsAgentSkills` (`claude`, `agents` or `all`) and, for the root of the repository, `AbstractionsAgentSkillsRoot`, in its
`Directory.Build.props`. `HerreruudAgentSkills` and `HerreruudAgentSkillsRoot` work too.
