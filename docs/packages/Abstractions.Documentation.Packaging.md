---
summary: What the documentation of a product references: what a documentation library declares, and the build that embeds its pages and writes their navigation.
---
# Packaging

What a documentation library declares, and the build that makes it a package that a documentation site shows: its sections and categories, the switches it offers in the site's navbar, its live examples and their settings, and its Markdown pages, images and the text of its examples, embedded in its assembly. It depends on nothing but .NET, so that a library of any package can document itself with it.

## Installation

```
dotnet add package Abstractions.Documentation.Packaging
```

The package is on the public Abstractions feed. It is for the documentation of a product, not for apps: reference it from a project of its own, the documentation library, which none of the product's packages reference. The library is a package of its own, which a documentation site installs, so reference Packaging as an ordinary dependency, not with `PrivateAssets="all"`: the library's assembly is made of its types.

## A documentation library

A project that references the package, with its pages as Markdown files with YAML front matter (`order`, `summary`), a folder per category. A library with live examples is a Razor class library, with the examples as `.razor` files in `Examples`; a library of Markdown only can be a plain class library. The project file says where the pages are:

```xml
<PropertyGroup>
  <DocumentationPagesFolder>$(MSBuildProjectDirectory)\..\..\docs\pages\</DocumentationPagesFolder>
</PropertyGroup>
```

The package's build targets embed the pages and the examples, copy the pages' images to be served with the library, and, in a Debug build, write the code of each example into the page after its marker:

```markdown
<!-- example: Layout/Blocks -->
```

The library describes itself; the site that shows it registers it:

```csharp
public static class MyDocumentation
{
    public static DocumentationLibrary Library { get; } = new("components", "My components",
        [new DocumentationSection("components", "My components", "/components", 10, [new("layout", "Layout", 10, "The layout of a page.")])],
        "Blazor components for my product.", typeof(MyDocumentation).Assembly);
}
```

An example's parameters are its settings, which the site shows as controls; `[ExampleChoices(...)]` narrows one to a few values, `[ExampleFiles(...)]` names an example's other files, and a type that the settings do not know is described by an `IExampleSettingType` in the library's `SettingTypes`.
