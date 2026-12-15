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

## Install

This theme is listed in the Orca community catalog. Install it from the plugin page:
https://www.onorca.dev/plugins/albuquerquesz/orca-github-light-theme

Then select the theme in Appearance settings and in the terminal theme settings.

The source of the colors is `themes/*.json` and `terminal/*.json`. The hex values in
this README are for reference only.

Maintainer note: the release tag is an annotated `vX.Y.Z` that matches `version` in
`orca-plugin.json`. Create a new tag for each version and never move an existing tag.

## Attribution

Adapted for Orca from the [GitHub Light Default upstream project](https://github.com/primer/github-vscode-theme).
The Orca token mapping is maintained here; this is an unofficial port.
Upstream MIT notices are included in [LICENSE](LICENSE).
