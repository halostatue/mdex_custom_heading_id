# MDExCustomHeadingId Usage Rules

MDExCustomHeadingId is an MDEx plugin that supports custom heading IDs using
the `{#id}` syntax. It has no configuration options of its own.

## Setup

Add the module to the `:plugins` option of `MDEx.new/1`:

```elixir
MDEx.new(markdown: "## Heading {#custom-id}", plugins: [MDExCustomHeadingId])
|> MDEx.to_html!()
```

Or attach it to an existing document:

```elixir
MDEx.new(markdown: "## Heading {#custom-id}")
|> MDExCustomHeadingId.attach()
|> MDEx.to_html!()
```

- Do not call `attach/2` and also list the plugin in `:plugins`; that attaches
  it twice.
- The second argument to `attach/2` is ignored.
- The plugin enables `unsafe: true` render options on the document, because it
  emits raw HTML. Do not add that option yourself, and do not rely on `unsafe`
  being off when this plugin is attached.

## Syntax

- The `{#id}` marker must be at the end of the heading and preceded by at
  least one space: `## Title {#my-id}`.
- IDs may contain only letters, numbers, hyphens, and underscores
  (`[-\w]+`). Anything else is left as literal text.
- Whitespace inside the braces is tolerated (`{ #id }`), but write `{#id}`.
- A marker with no preceding space (`## Title{#id}`), inside inline code
  (`` `{#id}` ``), or not at the end of the heading is not processed.
- Escape a marker with a backslash before the opening brace (`\{#id}`) to
  keep it as literal text. The backslash is removed from the output.
- Headings without a marker are not modified.

## ID Prefixes

The `:header_id_prefix` extension option is applied to custom IDs, in both the
`href` and the `id`. Use `:header_ids` with MDEx 0.12.0 and earlier.

```elixir
MDEx.new(
  markdown: "## Heading {#custom}",
  plugins: [MDExCustomHeadingId],
  extension: [header_id_prefix: "user-content-"]
)
```

This produces `id="user-content-custom"` and `href="#user-content-custom"`.

## Output

A heading with a custom ID is rendered as an HTML block:

```html
<h2><a href="#custom-id" aria-hidden="true" class="anchor" id="custom-id"></a>Heading</h2>
```

- The result is HTML, not a Markdown heading node. `MDEx.to_markdown!/1`
  produces that HTML, not `## Heading {#custom-id}`.
- Do not expect custom-ID headings to be matched by `MDEx.Heading` queries or
  transformations that run after this plugin's steps.
- Inline content in the heading (emphasis, links, code) is rendered to HTML
  inside the heading.

## Caveats

- Uniqueness is not checked. The author must avoid duplicate IDs, including
  collisions with auto-generated heading IDs from MDEx.
- Escaped markers (`\{#id}`) stay Markdown headings; only matched markers are
  converted to HTML.
- Only the last text node of a heading is inspected. A marker followed by
  inline formatting (for example `{#id} *x*`) does not match.
