---
order: 10
summary: Write the documentation of your product once, in Markdown in its repository, and have it shown with live examples on a documentation site.
---
# Documentation System

Write the documentation of your product once, as Markdown pages in the product's own repository, and read it in four places: in the repository, in
Azure DevOps, on GitHub when the repository is mirrored there, and on a documentation site, which shows the documentation of many products together,
with live examples of their components.

Your product's documentation is a documentation library: a small project in your repository that references `Abstractions.Documentation.Packaging`.

- **Your pages stay Markdown files.** They need no site to be read. The build writes their navigation into them, so that the way between them works in
  the repository too.
- **The project declares your documentation.** Its title, sections, group and tags are what a site shows it by.
- **The build makes it a package.** It embeds the pages, their images and your live examples in the library's assembly, which a site references.

Your repository knows nothing about the sites that show the documentation, and a site knows your documentation only by what the library declares.
`Abstractions.Documentation.Packaging` depends on nothing but .NET, and is on the public Abstractions feed. The packages that a site is built with are
separate, and are not needed to write or build a library.

<!-- overview -->

<!-- navigation -->
1. [Writing pages](writing-pages.md): Pages, their front matter, folders and index pages, links and images, and the navigation that the build writes into them.
2. [Writing style](writing-style.md): How to write a page: from the code, for the reader, facts rather than process, plain sentences, and code that works.
3. [A documentation library](documentation-library.md): The project that makes your pages a package, and the C# that declares its libraries, sections, group and tags.
4. [Live examples](examples.md): Components that run on the page beside their code, with settings above them, from .razor files of the library.
<!-- /navigation -->
