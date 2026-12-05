---
order: 20
summary: How to write a page: from the code, for the reader, facts rather than process, plain sentences, and code that works.
---
# Writing style

<!-- navigation -->
[Documentation System](index.md) › Writing style
<!-- /navigation -->

The pages are for the people who use your product: developers who want to know what it does for them and how to use it. They read to get something
done, often in the middle of other work, and often in a second language. Write so that a page answers their question quickly and is right.

<!-- navigation -->
**On this page**

- [Write from the code](#write-from-the-code)
- [Write for the reader, not about the code](#write-for-the-reader-not-about-the-code)
- [Facts, not process](#facts-not-process)
- [Sentences and words](#sentences-and-words)
- [Structure](#structure)
- [Code and examples](#code-and-examples)
- [Images](#images)
- [Links](#links)
<!-- /navigation -->

## Write from the code

- Write from the source, the XML documentation and the tests, not from memory, and keep a page honest about what the product does **today**.
- The names of types, members, parameters, options, properties, files, commands and menu items are exactly as in the code, in the same case. Check
  each one. A version number is the one that the code uses.
- A statement that is not checked is checked first, or left out.
- When the code changes, the pages that describe it change with it, in the same change.

## Write for the reader, not about the code

- Describe what a feature does for the person who uses it, not how it is built. A reader needs to know what is supported and how to use it, not
  that it is source-generated, reflected or cached, unless that changes what they do.
- Start from the problem the reader has: what they want to do, then how. A page on an option starts with what the option is for.
- Say what the default is, and what a reader has to do when the default does not fit.
- Say what a feature does **not** do, where a reader could expect it to (as "the client does not retry a request that timed out").
- Say why, briefly, when the reason helps the reader choose or avoid a mistake ("Commit the generated file: a build server does not run the
  generator").

## Facts, not process

- What is true is written as a fact, in the present tense: "The import stops at the first invalid row", not "The import should stop" or "We found
  that the import stops".
- A page does not say how a statement was checked, or that it was not: no "was tested", "was tried", "read from the source", "as seen when it ran",
  "for this page", "unverified".
- No future plans or promises ("will be added later"), and no history ("used to", "since version 2.0", "new in"): the changelog has the history.
- No marketing: no "powerful", "seamless", "simply", "just", "easy", "blazing". A plain description of what a feature does is the best argument for it.

## Sentences and words

- Short sentences, one point each. Plain, concrete words. Prefer the active voice: "The client sends the token", not "The token is sent by the
  client", unless who does it does not matter.
- Steps are imperative: "Right-click the project and choose …". Address the reader as "you" where it reads naturally, not as "the user" or "we".
- Use the precise word, and the same word for the same thing on every page. Do not vary a term for style. Use the product's own terms, and say
  what a term means the first time a page uses it, if a reader may not know it.
- Prefer exact verbs to loose ones: "checking for existence", not "asking"; "merge", not "sync"; "copies", "writes", "removes", not "handles".
- Spell out what a vague word stands for: not "some settings", but which.
- Keep one spelling (American or British) within a repository; what the code names keeps the code's spelling.

## Structure

- One `# ` title per page, then `##` sections and `###` subsections. Headings in sentence case ("Configuring the client"), saying what the section is
  about, so that "On this page" reads as a table of contents. A heading is not a question and does not end with a period.
- The first paragraph says what the page is about, for a reader who arrives from a search.
- One topic per page. When a page grows past a few screens, or covers two things a reader looks for separately, split it into a folder with an
  `index.md` and subpages.
- Order the pages of a folder from what most readers need to what few do.
- Say a fact in one place, and link to it from the others. A package README is the exception: it stands on its own.
- Lists for things that are parallel (options, steps, files); numbered lists only for steps in order. A table for a reference with several
  properties per item (an option, what it does, its values, its default).

## Code and examples

- Every code block has its language (`csharp`, `razor`, `xml`, `json`, `powershell`, `bash`). A block that is not code has `text` or none.
- An example is the smallest one that works, complete enough to copy: with the `using` or the setting it needs, and nothing that is not part of the
  point. Follow the code style of the repository in it.
- Show the common case first, and the options after it.
- Code that is meant to work is compiled or tested where the repository can (as live examples, which the site runs, or examples that a test compiles).
- File names, paths, types, members, properties, values and commands are in backticks: `appsettings.json`, `ClientOptions`, `true`.
- What a reader clicks is in bold, with `›` between the steps of a menu: **Tools** › **Options**. The names are those that the user
  interface shows, in the same case.

## Images

- A screenshot where the reader has to find something in a user interface, and not for what text says as well.
- The alt text says what the image shows: `![The Options dialog with the settings of the client](...)`.
- Crop a screenshot to what the reader needs, and keep it in step with the user interface.

## Links

- Relative links to the `.md` file of a page, inline (see [writing pages](writing-pages.md)). A link text says where it goes, never "here" or "this page".
- Link to the place in a page with a heading's id when the page is long.
- Do not link to a private repository from a page that is published (a package README, a page of the site).

<!-- navigation -->
---

[‹ Previous: Writing pages](writing-pages.md) · [Up: Documentation System](index.md) · [Next: A documentation library ›](documentation-library.md)
<!-- /navigation -->
