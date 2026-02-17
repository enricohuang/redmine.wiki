# Wiki Formatting

Learn how to format text, create lists, tables, and more in wiki pages.

---

## Overview

Redmine wiki uses Textile markup for formatting. Here's a preview of what's possible:

![Wiki Formatting Examples](images/wiki-formatting-full.png)

---

## Text Formatting

### Basic Styles

| Syntax | Result | Description |
|--------|--------|-------------|
| `*bold*` | **bold** | Surround with asterisks |
| `_italic_` | *italic* | Surround with underscores |
| `+underline+` | underline | Surround with plus signs |
| `-strikethrough-` | ~~strikethrough~~ | Surround with hyphens |
| `@code@` | `code` | Surround with at signs |

### Example

```
This is *bold*, this is _italic_, and this is @inline code@.
```

---

## Headings

Create headings with `h1.` through `h6.`:

```
h1. Main Title
h2. Section
h3. Subsection
h4. Sub-subsection
```

**Rendered:**

# Main Title
## Section
### Subsection
#### Sub-subsection

---

## Lists

### Bullet Lists

Use asterisks for unordered lists:

```
* First item
* Second item
** Nested item
** Another nested item
* Third item
```

**Rendered:**
- First item
- Second item
  - Nested item
  - Another nested item
- Third item

### Numbered Lists

Use hash signs for ordered lists:

```
# First step
# Second step
## Sub-step A
## Sub-step B
# Third step
```

**Rendered:**
1. First step
2. Second step
   1. Sub-step A
   2. Sub-step B
3. Third step

---

## Links

### Wiki Links

| Syntax | Description |
|--------|-------------|
| `[[Page Name]]` | Link to wiki page |
| `[[Page Name|Display Text]]` | Link with custom text |
| `[[Page Name#anchor]]` | Link to specific section |

### Issue Links

| Syntax | Result |
|--------|--------|
| `#123` | Link to issue #123 |
| `##123` | Link with subject displayed |

### External Links

```
http://www.redmine.org
"Redmine":http://www.redmine.org
```

---

## Tables

Create tables with pipe characters:

```
|_. Header 1 |_. Header 2 |_. Header 3 |
| Cell 1 | Cell 2 | Cell 3 |
| Cell 4 | Cell 5 | Cell 6 |
```

**Rendered:**

| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1 | Cell 2 | Cell 3 |
| Cell 4 | Cell 5 | Cell 6 |

### Table Features

| Syntax | Effect |
|--------|--------|
| `|_. Header |` | Header cell |
| `|\2. Colspan |` | Span 2 columns |
| `|/2. Rowspan |` | Span 2 rows |

---

## Code Blocks

### Simple Code Block

```
<pre>
function hello() {
    console.log("Hello!");
}
</pre>
```

### Syntax Highlighted Code

```
<pre><code class="ruby">
def greet(name)
  puts "Hello, #{name}!"
end
</code></pre>
```

Supported languages: `ruby`, `python`, `javascript`, `java`, `c`, `cpp`, `sql`, `bash`, and more.

---

## Block Quotes

Use greater-than signs:

```
> This is a quote.
> It can span multiple lines.
```

**Rendered:**
> This is a quote.
> It can span multiple lines.

---

## Images

### Attached Images

```
!image_name.png!
```

### External Images

```
!http://example.com/image.png!
```

### Image Options

```
!image.png(Alt text)!
!>image.png!  (right-aligned)
!<image.png!  (left-aligned)
```

---

## Horizontal Rules

Create a horizontal line with three or more hyphens:

```
---
```

---

## Special Formatting

### Superscript and Subscript

```
Text^superscript^
Text~subscript~
```

### Preformatted Text

For preformatted text that preserves spacing:

```
<pre>
    This text
    preserves     spacing
    and line breaks
</pre>
```

---

## Quick Reference

| Format | Syntax | Result |
|--------|--------|--------|
| Bold | `*text*` | **text** |
| Italic | `_text_` | *text* |
| Code | `@text@` | `text` |
| Heading | `h2. Title` | ## Title |
| Bullet | `* item` | - item |
| Numbered | `# item` | 1. item |
| Link | `[[Page]]` | [Page] |
| Issue | `#123` | #123 |
| Table | `| cell |` | table cell |

---

## Next Steps

- [Mermaid Diagrams](User-Guide-Wiki-Diagrams)
- [Back to Wiki Guide](User-Guide-Wiki)

---

[← Back to Wiki Guide](User-Guide-Wiki)
