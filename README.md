# GitHub Light (Primer) for Orca

A light application theme based on GitHub's default light palette (Primer), with matching
terminal colors.

Select **GitHub Light (Primer)** in Appearance settings for the app and in terminal theme settings
for matching ANSI colors. Includes syntax colors for source files and Markdown.

The page and the editor are white (`#ffffff`). Cards, muted surfaces and the sidebar are
`#f6f8fa`, the same canvas step GitHub uses for panels. Secondary controls use `#eaeef2`,
selection and hover use `#e6ebf1`, and borders are `#d1d9e0`. Body text is `#1f2328`.

Muted text uses `#59636e`, which clears 4.5:1 on the card and secondary surfaces. The
primary button is `#0969da` with white text, and links use the same blue. Syntax colors
follow the GitHub Light Default set: keywords `#cf222e`, strings `#0a3069`, functions
`#8250df`, types `#953800`, constants and attributes `#0550ae`.

Chat uses the same palette: your messages sit on `#eaeef2`, and added or removed lines
use `#1a7f37` and `#cf222e`. Orca paints code blocks inside chat with its own highlighter,
not this theme's syntax list, so those snippets keep that built-in coloring.

The terminal uses GitHub's light ANSI set. Bright white (`#8c959f`) is GitHub's own value
and is low contrast on a white background by design.

## Release

The repository is the source. It is not in the community catalog until both of these
land on the default branch's release commit:

```sh
git tag -a v1.0.1 -m v1.0.1 && git push origin v1.0.1
gh repo edit albuquerquesz/orca-github-light-theme --add-topic orca-plugin
```

The tag must match `version` in `orca-plugin.json`. Bump the version before tagging
again. The listing will be at
https://www.onorca.dev/plugins/albuquerquesz/orca-github-light-theme.

## Attribution

Adapted for Orca from the [GitHub Light Default upstream project](https://github.com/primer/github-vscode-theme).
The Orca token mapping is maintained here; this is an unofficial port.
Upstream MIT notices are included in [LICENSE](LICENSE).
