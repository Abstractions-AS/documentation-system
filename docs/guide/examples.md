---
order: 40
summary: Components that run on the page beside their code, with settings above them, from .razor files of the library.
---
# Live examples

<!-- navigation -->
[Documentation System](index.md) › Live examples
<!-- /navigation -->

If your product has Blazor components, its pages can show them running, beside their code. An example is a `.razor` file in the library's examples
folder, by category:
`Examples/Forms/TextFields.razor` is `Forms/TextFields`. A page shows it with a marker on a line of its own:

```markdown
<!-- example: Forms/TextFields -->
```

A Debug build writes the example's code in a `razor` block below the marker, so that the page shows it in the repository too; edit the example, not the
block. A marker that names an example that does not exist is a warning of the build. On the site, the example has three tabs: Preview, the component;
Code, its file; and HTML, what it rendered.

<!-- navigation -->
**On this page**

- [Settings](#settings)
- [On the site](#on-the-site)
- [On a static page](#on-a-static-page)
<!-- /navigation -->

## Settings

Each `[Parameter]` property of an example is a control above its tabs, whose value the preview gets:

| Type | Control |
| --- | --- |
| `bool` | A switch |
| an enum | A dropdown |
| a `[Flags]` enum | A checkbox for each flag |
| `bool?` | A dropdown with None |
| `string` | A text field |
| `int` | A number field |

The property's initial value is the setting's, the control is labelled by its name, or by `[DisplayName("...")]`, and `[Description("...")]` is its
tooltip (both System.ComponentModel). Other types are left out, unless the library registers an `IExampleSettingType` for them in its `SettingTypes`,
as a library of components does for a color type of its own.

- `[ExampleChoices(...)]` gives a `string` or an `int` a few values, as a dropdown rather than a field (`null` is None), and narrows an enum to the values
  that have an effect.
- `[ExampleFiles("Dialogs/RenameModal")]` shows the example's other files on its Code tab, as a modal that it opens.
- Name a setting after what it sets (`NavbarColor`, `IconSize`), not `Color` or `Size`, which would hide types of the same names in the example.

## On the site

The navbar of a page whose library has examples has the options: the library's switches (as a version of a CSS framework), the render mode and prerendering, in
a dropdown. The examples can be tried in each render mode. The pages of a library without examples have none, and are rendered in Auto.

## On a static page

Some components are meant for a static page, one without a render mode, as the fields of a form that the browser posts. Their examples go on a page
with `render: static` in its front matter (a Razor page: .NET's `[ExcludeFromInteractiveRouting]`), which a site renders without a render mode, whatever
the navbar's render mode says; the navbar shows Static. An interactive example can not show them: Blazor renders a component in the render mode of the
page around it.

- **The tabs work without .NET**: the site's script switches them, colors the code, and fills the HTML tab from the preview.
- **No settings**: the settings bar sets the parameters as the reader goes, which a static page can not. The example shows its point with the parameters'
  initial values, so give it the ones it needs.
- **A form posts to the page's own address**, and the site renders the page again with the result. Name each form after its example
  (`FormName="forms-static-field"`), as every form of the page posts to that address; `Enhance` updates the page in place.
- **Say on the page what static means for its examples**: that they run on the server only, and what the reader sees of that (a post, a page that
  comes back).

<!-- navigation -->
---

[‹ Previous: A documentation library](documentation-library.md) · [Up: Documentation System](index.md)
<!-- /navigation -->
