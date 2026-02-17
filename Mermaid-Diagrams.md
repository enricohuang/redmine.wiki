# Mermaid Diagrams

This Redmine fork includes built-in support for rendering [Mermaid](https://mermaid.js.org/) diagrams in Markdown (CommonMark) code blocks. Write fenced code blocks with the `mermaid` language tag and they render as SVG diagrams when viewing issues, wiki pages, and anywhere else Redmine processes Markdown.

## Requirements

- CommonMark text formatting enabled (Administration > Settings > General > Text formatting)
- Internet access (Mermaid.js is loaded from jsDelivr CDN)

## Screenshots

### Wiki Page

Flowchart, sequence diagram, and pie chart rendered on a wiki page. Regular code blocks (e.g. Ruby) are unaffected.

![Wiki page with mermaid diagrams](screenshots/mermaid_wiki.png)

### Issue Page

Mermaid diagrams in issue descriptions render identically. Class diagram and state diagram shown.

![Issue page with mermaid diagrams](screenshots/mermaid_issue.png)

## Supported Diagram Types

All diagram types supported by Mermaid.js v11 work out of the box, including:

- Flowchart / Graph
- Sequence Diagram
- Class Diagram
- State Diagram
- Entity Relationship Diagram
- Gantt Chart
- Pie Chart
- Git Graph
- Mindmap
- Timeline

See the [Mermaid documentation](https://mermaid.js.org/intro/) for the full list and syntax reference.

## Usage

In any Markdown text field (issue description, wiki page, comments, etc.), write a fenced code block with the `mermaid` language tag:

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[OK]
    B -->|No| D[Try Again]
    D --> B
```
````

When the page is viewed, the code block is replaced with a rendered SVG diagram.

## How It Works

1. Redmine's CommonMark pipeline converts `` ```mermaid `` blocks into `<pre><code data-language="mermaid">` HTML elements
2. A script module in the page layout detects these elements
3. The script dynamically imports Mermaid.js from jsDelivr CDN and renders the diagrams as SVG
4. Pages without mermaid blocks have no rendering overhead (the script exits early)

Non-mermaid code blocks are completely unaffected.

## Resources

- [Mermaid Live Editor](https://mermaid.live/) - Test diagrams before adding to Redmine
- [Mermaid Documentation](https://mermaid.js.org/intro/) - Full syntax reference
