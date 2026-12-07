---
order: 10
summary: Pages, their front matter, folders and index pages, links and images, and the navigation that the build writes into them.
---
# Writing pages

<!-- navigation -->
[Documentation System](index.md) › Writing pages
<!-- /navigation -->

A page is a Markdown file in the pages folder of your documentation library (`DocumentationPagesFolder`, as `docs\`). It reads well in the repository,
on GitHub and in Azure DevOps, and a site shows it with its own menu, breadcrumb and "On this page".

<!-- navigation -->
**On this page**

- [A page](#a-page)
- [Folders and index pages](#folders-and-index-pages)
- [The navigation that the build writes](#the-navigation-that-the-build-writes)
- [Links and images](#links-and-images)
- [Package READMEs](#package-readmes)
<!-- /navigation -->

## A page

```markdown
---
order: 30
summary: The options of the client, where an app sets them, and their defaults.
---
# Configuring the client

What the page is about, in a sentence or two.

## A section
```

- **Front matter**, between two `---` lines at the top, one `key: value` on each line:
  - `order`: the place of the page among the pages of its folder, 100 when it is left out; pages of the same order are in the order of their titles.
  - `summary`: one sentence about what the page is for. The lists of the index pages and the boxes of a site show it.
  - `title`: only when the title in the menu is not the `# ` heading; `category`: only when it is not the folder.
  - `render: static`: only for a page whose examples are meant for a static page, as a form that the browser posts; a site renders it without a render
    mode (see [live examples](examples.md#on-a-static-page)).
- **One `# ` heading**, the title, then `##` sections and `###` below them. A page with two or more `##` sections gets "On this page".

## Folders and index pages

- A folder with an `index.md`, or a `README.md`, which GitHub and Azure DevOps show for a folder, is a part of the documentation, and that page is its page.
  A folder has one of them; with both, `index.md` is the folder's page.
- The folders below a section's folder are its categories, and a folder within a category is a page with subpages.
- A folder without either, as a flat folder of package READMEs, is not part of the navigation, and the build leaves its pages as they are. A library
  can still show such pages, as files of a section (see [a documentation library](documentation-library.md)).
- A page's file name is its address: lower case, with `-` between the words.

## The navigation that the build writes

A Debug build of your documentation library writes the navigation into the pages, between `<!-- navigation -->` and `<!-- /navigation -->`, which a site
leaves out, as it has its own:

- under the title, the way down to the page: `[Documentation](../README.md) › [Guide](index.md) › Configuring the client`;
- before the first `##` heading of a page with two or more, "On this page": the `##` headings, linked to the anchors that GitHub and Azure DevOps give
  them;
- at the end, the page before, the index above and the page after, among the pages of its folder;
- in an index page, at its `<!-- overview -->` (or at its end), the numbered list of its pages and folders, with their summaries.

It is written from the pages alone: their titles, `order` and `summary`. To change it, change those, and build. Never edit it by hand. A build server
never writes it: a test of your library fails there for a page whose navigation is out of date (see [a documentation library](documentation-library.md#tests)).

If the other pages of your repository are written by hand, limit the navigation to some folders, its roots, and start every way down at a page above
them, its top (`DocumentationNavigationRoots`, `DocumentationNavigationTop`).

## Links and images

- Link to another page with a relative link to its `.md` file, inline: `[configuring the client](configuring-the-client.md)`,
  `[the defaults](options.md#defaults)`. A site rewrites it to the page's address, also when the page is in another library of the same project.
- A link to a page that a site does not have, as a page outside the pages folder, or of a library that the site does not show, is its text there.
- A link out of the site (`https://`) opens in a new tab.
- An image is a file in the pages folder, linked relatively: `![The settings dialog](images/settings.png)`. The build copies the images into the
  library's `wwwroot/pages`, which serves them.

## Package READMEs

The README of a package is read on the feed and on nuget.org, where the repository is not. It stands on its own: what the package is for, how to install
it, and a minimal example, with no relative links or images. Its title says what the package is, and its install command names the package. A library can
show it as a page, with a summary in its front matter; leave the front matter out of the README that you pack.

<!-- navigation -->
---

[Up: Documentation System](index.md) · [Next: Writing style ›](writing-style.md)
<!-- /navigation -->
