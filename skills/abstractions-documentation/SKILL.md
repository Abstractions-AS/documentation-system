---
name: abstractions-documentation
description: Writing and maintaining the documentation of a product for the Abstractions documentation site with Abstractions.Documentation.Packaging - Markdown pages with front matter (order, summary, title), sections, categories, index pages and folders of subpages, the navigation that the build writes between navigation markers, the overview marker, live Blazor examples with example markers and settings, images next to the pages, relative links that work in the repository, on GitHub, in Azure DevOps and on the site, package READMEs, the changelog, and the writing style. Use when adding, changing, moving or reviewing a documentation page, a package README or a changelog entry, when setting up a documentation library (DocumentationLibrary, DocumentationSection, DocumentationCategory, DocumentationPagesFolder), when updating Abstractions.Documentation.Packaging, or when a build or a test reports a page whose example code blocks or navigation are out of date.
---

# Writing documentation for the Abstractions documentation site

The documentation of a product is Markdown in its repository, and **the Markdown is the product**: the same page is read in the repository, in
Azure DevOps, on GitHub, and on the documentation site, which shows the documentation of many products. A page has to read well in all four, so it
links relatively, carries its own navigation, and has its images next to it.

A product's documentation is a **documentation library**: a project that references `Abstractions.Documentation.Packaging`, declares the library
(its sections and categories) and embeds the pages. The site registers the library and shows it. Setting one up is in
[references/documentation-library.md](references/documentation-library.md). How to write is in [references/writing-style.md](references/writing-style.md):
read it before writing a page.

**After updating `Abstractions.Documentation.Packaging`**, read "To adopt" in its changelog, `references/changelog.md` of this skill (it comes with the
package, so it is that of the version you have), for each version since the one you had, and go through the checklist in [references/documentation-library.md](references/documentation-library.md#updating-packaging): a new version can add what a library
declares, and a build that passes does not say that the library uses it.

Some parts of a page are written by the build. **Never edit them by hand**: change what they are built from, and build (see below).

## Where a page goes

The pages are in the folder that the library's project file names, `DocumentationPagesFolder` (as `docs\`).

- A **section** is a part of the library on the site, with its own address (as Getting started and Reference). A section with a `Folder` has the
  pages of that folder. The section without one has the rest.
- The pages at the top of a section's folder are the section's **own pages**, in order. Each folder below it is a **category**, whose key is the name
  of the folder (`layout`, `forms`), declared in the library with its title, order and summary.
- A folder within a category, with an `index.md`, is a **page with subpages**: the `index.md` is the page, at the address of the folder, and the other
  pages in the folder are its subpages (`forms/field-types/index.md` is "Field types", `forms/field-types/text.md` one of its subpages).
- Every section and category folder has an `index.md`, or a `README.md`, which GitHub and Azure DevOps show for a folder: the page of the section or
  the category. A folder has one of them; with both, `index.md` is its page.
- A folder without either (as `docs/packages`, with the package READMEs) is not part of the navigation, and the build leaves its pages alone.

A page's file name is its address: lower case, words joined by `-` (`configuring-the-client.md` is `.../configuring-the-client`). Renaming or moving a page
changes its address and breaks links to it: search the pages for links to it, and change them.

## A page

```markdown
---
order: 30
summary: The options of the client, where an app sets them, and their defaults.
---
# Configuring the client

What the page is about, in a sentence or two, for the reader who arrives here.

## A section
```

- **Front matter** is YAML between two `---` lines at the very top, one `key: value` per line, a value on one line, no quotes needed.
  - `order`: the position among the pages of its folder, 100 when it is left out; pages of the same order are in the order of their titles. Leave gaps
    (10, 20, 30) so that a page can go in between.
  - `summary`: one sentence on what the page is for, from the reader's side. It is shown in the list of the index page above, in the boxes on the site,
    and in the site's overviews. Every page has one.
  - `title`: only when the title in the menu differs from the `# ` heading.
  - `category`: only when it is not the folder.
  - `render: static`: only on a page whose examples are meant for a static page (see [live examples](#live-examples)).
  - A library can read keys of its own, which its repository describes.
- **One `# ` heading**, the title, right after the front matter. Then `##` sections, and `###` below them. A page with two or more `##` sections gets
  "On this page" on the site, from its `##` and `###` headings. The id of a heading is its text in lower case, with `-` for spaces
  (`## Exporting to PDF and CSV` is `#exporting-to-pdf-and-csv`).
- The index page of a section or category has the same `order` and `summary` in its front matter as the library declares in C#: the navigation in
  the Markdown is built from the pages, and the site's from the declarations, so they must agree.

## What the build writes

A **Debug build of the library on a developer's machine** writes these into the pages. It never does on a build server, where the tests of the
library fail for a page that is out of date instead. So after a change, build the library in Debug, look at what it changed, and keep it.

- **The navigation**, between `<!-- navigation -->` and `<!-- /navigation -->`, which the site leaves out, as it has its own menu and breadcrumb:
  - under the `# ` heading, the way down to the page: `[Reports](index.md) › Configuring the client`;
  - before the first `## ` heading of a page with two or more, "On this page": the list of its `##` headings, linked to the anchors that GitHub and
    Azure DevOps give them (the site has its own, beside the page). A heading is written for it too: short, and unique on its page;
  - at the end, after a `---`, the page before, the index above and the page after, among the pages of its folder;
  - in an index page, at the marker `<!-- overview -->`, the numbered list of its pages and folders with their summaries. Put the marker where the list goes,
    on a line of its own; without one, the build adds it at the end. On the site, the boxes of the pages are shown there instead.

  The navigation is built from the titles, `order` and `summary` of the pages. To change it, change those, and build. A page that is added, moved or
  renamed changes the navigation of the pages around it too: commit them all.
- **The code of the examples**, the `razor` code block after each `<!-- example: Category/Name -->` marker, from the example's `.razor` file. Edit the
  example, not the block.

`DocumentationUpdateNavigation=false` and `DocumentationUpdateExampleCodeBlocks=false` turn them off.

## Links and images

- Link to another page with a **relative link to its `.md` file**: `[configuring the client](configuring-the-client.md)`, `[the layout](../layout/index.md)`,
  and to a heading of it with `#`: `[the defaults](options.md#defaults)`. Inline links only, no reference-style links. They work in the
  repository, on GitHub and in Azure DevOps, and the site rewrites them to its addresses, also between the sections of a library.
- A link to a page **outside the pages folder** has no address on the site, so it is dead there. Write it as text, or link to its public address.
- A link out (`https://…`) opens in a new tab on the site. Link to public pages only, never into a private repository.
- An **image** is a file next to the page or in a folder below it (`images/menu.png`), or elsewhere in the pages folder, linked relatively:
  `![The settings dialog](images/settings.png)`. The build copies the images of the pages folder into the library's
  `wwwroot/pages` (generated: git ignores it), which serves them. PNG, JPEG, GIF, SVG and WebP. The alt text says what the image shows.
- A link text says where it goes: `see [choosing the runtime](runtimes.md)`, not `see [here](runtimes.md)`.

## Live examples

A library of Blazor components shows its components running, beside their code: a `.razor` file in the library's `Examples` folder
(`Examples/Layout/Blocks.razor`), and a marker on a line of its own where the page shows it:

```markdown
<!-- example: Layout/Blocks -->
```

The build writes the code block below the marker. On the site, the example is shown in tabs: Preview, Code (its file) and HTML (what it rendered).
An example's `[Parameter]` properties become settings above the tabs. See
[references/documentation-library.md](references/documentation-library.md#examples).

**A static page.** A component meant for a page without a render mode (the fields of a form that the browser posts, a chart rendered on the server)
is shown on a page with `render: static` in its front matter (a Razor page: .NET's `[ExcludeFromInteractiveRouting]`): the site renders it without a
render mode, whatever the navbar's render mode says. An example on an interactive page can not show it, as Blazor renders a component in the render mode
of the page around it. Use it only for such components; a page of the others stays interactive, so that they can be tried in each render mode.

- The tabs work without .NET there; the settings bar is left out, so the example shows its point with its parameters' initial values.
- A form posts to the page's own address: name it after its example (`FormName="forms-static-field"`), as every form of the page posts there.
- The page's text says what static means for its examples: that they run on the server only, and what the reader sees of it (a post, the page coming
  back).

## Package READMEs

The README of a package is a page of its own (as `docs/packages/<PackageId>.md`), packed as its `README.md`, and read on the feed and on nuget.org,
where the repository is not. So it stands on its own:

- what the package is for, how to install it, the setup it needs, and a minimal example;
- no links to files in the repository, and no relative links or images, which the feed can not resolve; links to public pages (the site,
  Microsoft's documentation, a framework's own site) are fine;
- no version history: that is the changelog's.

The depth is in the pages of the library, which the README can link to by their public address on the site.

## The changelog

`CHANGELOG.md` records what changes for the people who use the product, written for them, in its unreleased section, with the change itself: a new
or changed feature, option, default or output, and a fix they would notice. A change that is not compatible goes under "Breaking", with what to
change. The pages describe the product as it is, without "new in" notes or a "What's new" section: what changed is the changelog's.

## Files

- Markdown files have CRLF line endings and no byte order mark (unless the repository says otherwise).
- A page or an image that no project owns is a solution item: add it to the `.slnx` by hand, in the solution folder of its folder.
- Write from the code: the names of types, members, options, properties, commands and menu items are exactly as in the code. Check each one.

## Before handing a change over

1. The page has front matter with `order` and `summary`, one `# ` heading, and follows the writing style.
2. Every name in it is checked against the code, and every link and image resolves from the page's own folder.
3. The library is built in Debug, and the navigation and code blocks it wrote are part of the change.
4. The tests of the library pass (they check the code blocks and the navigation).
5. New files are in the `.slnx`, and the changelog has the change, if the people who use the product would notice it.
6. A change that shows on the site is looked at on the site.
