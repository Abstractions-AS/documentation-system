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

The property's initial value is the setting's, and `[Description("...")]` (System.ComponentModel) is its tooltip. Other types are left out, unless the
library registers an `IExampleSettingType` for them in its `SettingTypes`, as a library of components does for a color type of its own.

- `[ExampleChoices(...)]` gives a `string` or an `int` a few values, as a dropdown rather than a field (`null` is None), and narrows an enum to the values
  that have an effect.
- `[ExampleFiles("Dialogs/RenameModal")]` shows the example's other files on its Code tab, as a modal that it opens.
- Name a setting after what it sets (`NavbarColor`, `IconSize`), not `Color` or `Size`, which would hide types of the same names in the example.

## On the site

The navbar of a page whose library has examples has the options: the library's switches (as a version of a CSS framework), the render mode and prerendering, in
a dropdown. The examples can be tried in each render mode. The pages of a library without examples have none, and are rendered in Auto.

<!-- navigation -->
---

[‹ Previous: A documentation library](documentation-library.md) · [Up: Documentation System](index.md)
<!-- /navigation -->
