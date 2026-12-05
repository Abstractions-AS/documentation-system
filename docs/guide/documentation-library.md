---
order: 30
summary: The project that makes your pages a package, and the C# that declares its libraries, sections, group and tags.
---
# A documentation library

<!-- navigation -->
[Documentation System](index.md) › A documentation library
<!-- /navigation -->

A documentation library is a project in your product's repository that references `Abstractions.Documentation.Packaging`, declares the product's
documentation, and embeds its pages. It references nothing of a site.

<!-- navigation -->
**On this page**

- [The project](#the-project)
- [Declaring the library](#declaring-the-library)
- [Several libraries in one project](#several-libraries-in-one-project)
- [Tests](#tests)
<!-- /navigation -->

## The project

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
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

- The Razor SDK makes the images of the pages static web assets of the library, and compiles its live examples. A library without either can use
  `Microsoft.NET.Sdk`.
- A site can run the library in WebAssembly, so it uses only what the browser supports.
- The library is a package of its own. Publish it with each release of your product, with the same version, to the feed that the documentation site
  installs it from, not to your product's feed. Only this project references `Abstractions.Documentation.Packaging`: your product's packages do not,
  so the people who use your product never get it.
- Reference `Abstractions.Documentation.Packaging` as an ordinary package, not with `PrivateAssets="all"`: the library's assembly is made of its types,
  so a site that installs your library needs them too. Its build steps (the pages, the navigation, the code blocks) run only in the project that
  references it directly.
- Add `wwwroot/pages/` of the project to `.gitignore`: the build copies the images there.

The properties of the build:

| Property | What it does | Default |
| --- | --- | --- |
| `DocumentationPagesFolder` | The folder of the pages and their images: the pages are embedded, and the images copied to `wwwroot/pages`. | none: nothing is done |
| `DocumentationExamplesFolder` | The folder of the live examples, `.razor` files, which are embedded too. | `Examples` in the project |
| `DocumentationNavigationRoots` | The folders whose pages have navigation, separated by `;`, by their paths in the pages folder. | every page |
| `DocumentationNavigationTop` | The page that every way down starts at, as `README.md`. | none |
| `DocumentationUpdateNavigation` | `false` stops writing the navigation into the pages. | on, in Debug, not on a build server |
| `DocumentationUpdateExampleCodeBlocks` | `false` stops writing the code of the examples into the pages. | on, in Debug, not on a build server |
| `AbstractionsAgentSkills` | `claude`, `agents`, or both (`claude;agents`): copies the package's agent skill on writing documentation into `.claude/skills` or `.agents/skills`, so that an agent that works in your repository follows these pages. | none: nothing is copied |

## Declaring the library

A static class declares the library, with the namespaces `Abstractions.Documentation` and `Abstractions.Documentation.Navigation`:

```csharp
public static class ReportsDocumentation
{
    public static DocumentationLibrary Library { get; } = new("reports", "Reports",
        [new DocumentationSection("reports", "Reports", "/reports", 10, [], Folder: "guide")],
        "Export the data of your app to Excel and PDF.",
        typeof(ReportsDocumentation).Assembly)
    {
        Group = "Libraries",
        Tags = ["Excel", "PDF"],
        Distributions =
        [
            DocumentationDistribution.NuGetOrg("MyCompany.Reports", "MyCompany.Reports.Pdf") with { From = ReleaseChannel.Preview },
            DocumentationDistribution.NuGetFeed("MyCompany", "https://pkgs.dev.azure.com/my-organization/_packaging/public/nuget/v3/index.json",
                "MyCompany.Reports", "MyCompany.Reports.Pdf"),
        ],
        Repositories =
        [
            DocumentationRepository.AzureDevOps("https://dev.azure.com/my-organization/Reports/_git/Reports"),
            DocumentationRepository.GitHub("https://github.com/my-organization/reports") with { From = ReleaseChannel.Stable },
        ],
    };
}
```

- `DocumentationLibrary(key, title, sections, summary, assembly)`: the key is unique on a site; the assembly has the embedded pages, the examples and the
  images.
- A section, `DocumentationSection(Key, Title, BaseUrl, Order, Categories, Folder, Summary, Files)`, has a key that is unique on a site, and an address
  that is your product's, without brand or repository (`/reports`), so that it stays when the product is rebranded or moves. `Folder` is the folder of
  its pages; `Files` are pages that are not in it, as the READMEs of your packages in a flat folder, each a `DocumentationFile(Path, Address)` (the one
  without an address is the section's own page).
  Name the optional parts, as `Folder:` in the example: what 1.x adds to a section, a library or a distribution comes as a property to set, so a library
  compiled against an older version of the package keeps working on a site that has a newer one.
- A category, `DocumentationCategory(Key, Title, Order, Summary)`, is a folder of a section, by its name. The `order` and `summary` of its `index.md` are
  the same as declared, and a test of the library compares them.
- `Group` and `Tags` are free text, which a site takes as keys (`Visual Studio` is `visual-studio`), with names, order and text from its own
  vocabulary. Use the groups and tags that the site already has where they fit.
- `Brand` is the repository's `AbstractionsBrand` (below), or else the first part of the library's assembly name (`MyCompany.Reports.Documentation` is
  `MyCompany`), unless it is set. A site of one brand shows its libraries only.
- `IsPublic` is `true` unless it is set. Set it to `false` for the documentation of internal packages: a site on the internet leaves the library out,
  and so does the front page of a GitHub organization.
- `Version` is the version of the package unless it is set: the build of the library writes it into the assembly, so publish the documentation package
  with the version of your product. A site shows it beside the library's name, in its box and in the menu, marked when it is a prerelease. Set it to
  `null` for a library that has no version of its own.
- `Packages` is the ids of the packages it documents unless it is set: those whose README is a page of a section, `packages/<package id>.md` (as each
  package's README is named after it). A site lists them in its catalog, with the agents that read it; set it for a library that does not list its
  packages' pages.
- `Distributions` are the places where your product is published, and what is there: `DocumentationDistribution.NuGetOrg(ids…)`,
  `NuGetFeed(title, source, ids…)` for a feed of your own (its service index is the source a client restores from),
  `VisualStudioMarketplace(itemName, name)` (with the extension's name there, which a site shows rather than the item name), `DockerHub(image)`,
  `Npm(names…)` and `Other(title, url, items…)`. A site shows where to get the version it
  documents, in the library's box, and its catalog lists each place with its packages and, for a NuGet feed, its source, so that an agent knows what to
  add to `nuget.config`. `From` is the first channel whose versions a place has (`ReleaseChannel.Alpha`, every version, unless it is set; the
  Marketplace, which has no prereleases, is `ReleaseChannel.Stable`): a product that publishes to nuget.org only from its previews sets
  `ReleaseChannel.Preview` there, and the site leaves nuget.org out for an alpha or a beta. A feed that needs credentials has `IsPublic = false`, and a
  site that shows only what is public leaves it out.
- `Repositories` are the repositories of your product: `DocumentationRepository.AzureDevOps(url)`, private, where the source usually is, and
  `DocumentationRepository.GitHub(url)`, public, as a mirror of each release, with `From = ReleaseChannel.Stable`, whose issues a site links to. A url
  is the root of its repository, not a folder in it, as the issues are below the root. A site links to those that have the version it documents, and
  shows a private one as needing a sign-in; the front page of a GitHub organization links to the public one on GitHub. The build of the library finds
  the repository in Azure DevOps with SourceLink, when the library declares none there. `GitHubUrl`, which said only the mirror, is obsolete: setting
  it adds a GitHub repository with the stable versions.
- **The facts the packages' metadata is written from too**: the build of the library writes the repository's `AbstractionsBrand` and `AbstractionsGitHubUrl`,
  MSBuild properties of its `Directory.Build.props`, into the library's assembly, and the library takes them as its `Brand` and as a GitHub mirror of each
  release in its `Repositories`, unless it sets them. The same properties give your packages their project address and their repository (the build props
  of `Abstractions.Conventions.Toolchain`), so the packages and the site agree.
- `Url` is the library's address, where a list of the libraries links to: that of its section without a folder, or else of its first section, unless it
  is set.
- `Switches`, `SettingTypes` and `PageEnd` are for a library of components: the dropdowns of the navbar while one of its pages is shown, types of the
  examples' settings, and Markdown that the site adds at the end of a page.

## Several libraries in one project

When one repository has several products, as a main package and two small packages that it uses, each can be a library of its own: declare a library for
each, with the same assembly, and give every section of each a folder or files of its own. A link from one to another goes to the library that has the
page. Split the public and the internal parts of a product the same way, with `IsPublic` on the internal library.

## Tests

The build writes the navigation and the code of the examples only on a developer's machine, so the library's tests are what notice a page that was not
built. For each page, they compare it with what the build would write:

```csharp
var updated = PageNavigation.Update(pages, roots, top);
Assert.AreEqual(pages[page], updated[page]);
```

`pages` has the text of every page of the pages folder, by its path in it, as `guide/index.md`. `PageNavigation` and `ExampleMarkers` are in
`Abstractions.Documentation.Content`.

They also review what the library declares, as every property of `DocumentationLibrary` is optional, and a build that passes does not say that one is
missing: `DocumentationLibraryReview.Of(library)` finds packages without a place to get them, nuget.org with every channel, and a repository's folder in
place of its root. A finding that your library has a reason for is left out by its `Code`, with the reason.

```csharp
Assert.IsEmpty(DocumentationLibraryReview.Of(MyDocumentation.Library));
```

After an update of `Abstractions.Documentation.Packaging`, read "To adopt" in its changelog for each version since yours: a new version can add what a
library declares, which nothing asks for.

<!-- navigation -->
---

[‹ Previous: Writing style](writing-style.md) · [Up: Documentation System](index.md) · [Next: Live examples ›](examples.md)
<!-- /navigation -->
