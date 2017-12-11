Here's the current draft for a guideline to write the SVG used in the icon set sources. It's still in progress, and feel free to review.

1. Remove any internal `style` reference (`fill` attributes excepted to make the icon readable, they will get removed in the grunt process).
2. Remove any `xml:space` and `enable-background`.
3. Remove any "generator" comment (keep comments that might be added to clarify the SVG)
4. Remove any superfluous `id` or `class` attribute, or rename the ones that are useful to be referenced specifically.
5. Remove any superfluous nesting.
6. Make sure the cleaned up SVG still renders as the original.

See [this SVG](https://github.com/Automattic/gridicons/blob/b5d36227e554502e78c403c27e6779fc46c470fd/sources/svg/gridicons-create.svg?short_path=34ad600) for reference.