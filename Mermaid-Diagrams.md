# Mermaid Diagrams

This Redmine fork includes built-in support for rendering [Mermaid.js](https://mermaid.js.org/) diagrams. Write diagrams in Markdown fenced code blocks, and they render as beautiful SVG graphics.

## Quick Start

In any Markdown text field (issue descriptions, wiki pages, comments), write a fenced code block with the `mermaid` language tag:

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[OK]
    B -->|No| D[Try Again]
    D --> B
```
````

When viewed, the code block renders as an interactive diagram.

## Requirements

- CommonMark text formatting enabled (Administration > Settings > General > Text formatting)
- Internet access (Mermaid.js is loaded from jsDelivr CDN)
- Modern browser with ES module support

## Supported Diagram Types

All Mermaid.js v11 diagram types are supported:

### Flowchart

```mermaid
graph TD
    A[Start] --> B{Is it working?}
    B -->|Yes| C[Great!]
    B -->|No| D[Debug]
    D --> B
    C --> E[End]
```

````markdown
```mermaid
graph TD
    A[Start] --> B{Is it working?}
    B -->|Yes| C[Great!]
    B -->|No| D[Debug]
    D --> B
    C --> E[End]
```
````

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Redmine
    participant Database
    User->>Redmine: Create Issue
    Redmine->>Database: Save Issue
    Database-->>Redmine: Success
    Redmine-->>User: Issue Created
```

````markdown
```mermaid
sequenceDiagram
    participant User
    participant Redmine
    participant Database
    User->>Redmine: Create Issue
    Redmine->>Database: Save Issue
    Database-->>Redmine: Success
    Redmine-->>User: Issue Created
```
````

### Class Diagram

```mermaid
classDiagram
    Issue <|-- Bug
    Issue <|-- Feature
    Issue : +int id
    Issue : +String subject
    Issue : +create()
    Bug : +String severity
    Feature : +String priority
```

````markdown
```mermaid
classDiagram
    Issue <|-- Bug
    Issue <|-- Feature
    Issue : +int id
    Issue : +String subject
    Issue : +create()
    Bug : +String severity
    Feature : +String priority
```
````

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> New
    New --> InProgress : Assign
    InProgress --> Resolved : Fix
    Resolved --> Closed : Verify
    Resolved --> InProgress : Reopen
    Closed --> [*]
```

````markdown
```mermaid
stateDiagram-v2
    [*] --> New
    New --> InProgress : Assign
    InProgress --> Resolved : Fix
    Resolved --> Closed : Verify
    Resolved --> InProgress : Reopen
    Closed --> [*]
```
````

### Pie Chart

```mermaid
pie title Project Status
    "Completed" : 45
    "In Progress" : 30
    "Pending" : 25
```

````markdown
```mermaid
pie title Project Status
    "Completed" : 45
    "In Progress" : 30
    "Pending" : 25
```
````

### Entity Relationship Diagram

```mermaid
erDiagram
    PROJECT ||--o{ ISSUE : contains
    ISSUE ||--|{ JOURNAL : has
    USER ||--o{ ISSUE : creates
    USER ||--o{ JOURNAL : writes
```

````markdown
```mermaid
erDiagram
    PROJECT ||--o{ ISSUE : contains
    ISSUE ||--|{ JOURNAL : has
    USER ||--o{ ISSUE : creates
    USER ||--o{ JOURNAL : writes
```
````

### Gantt Chart

```mermaid
gantt
    title Project Timeline
    dateFormat  YYYY-MM-DD
    section Design
    Requirements    :a1, 2024-01-01, 7d
    Architecture    :a2, after a1, 5d
    section Development
    Implementation  :b1, after a2, 14d
    Testing         :b2, after b1, 7d
```

````markdown
```mermaid
gantt
    title Project Timeline
    dateFormat  YYYY-MM-DD
    section Design
    Requirements    :a1, 2024-01-01, 7d
    Architecture    :a2, after a1, 5d
    section Development
    Implementation  :b1, after a2, 14d
    Testing         :b2, after b1, 7d
```
````

### Git Graph

```mermaid
gitGraph
    commit
    commit
    branch develop
    checkout develop
    commit
    commit
    checkout main
    merge develop
    commit
```

````markdown
```mermaid
gitGraph
    commit
    commit
    branch develop
    checkout develop
    commit
    commit
    checkout main
    merge develop
    commit
```
````

## More Diagram Types

Mermaid.js supports many more diagram types:

- Mindmap
- Timeline
- Quadrant Chart
- Requirement Diagram
- C4 Diagrams
- Sankey Diagram
- XY Chart
- Block Diagram

See the [Mermaid documentation](https://mermaid.js.org/intro/) for the complete syntax reference.

## How It Works

1. When you save content with a `` ```mermaid `` code block, Redmine stores it as-is
2. CommonMark renders the block as `<pre><code data-language="mermaid">...</code></pre>`
3. A script on the page detects mermaid code blocks
4. Mermaid.js is dynamically loaded from CDN (only when needed)
5. The script transforms code blocks into rendered SVG diagrams

Regular code blocks (e.g., `ruby`, `javascript`) are completely unaffected.

## Performance

- **Lazy loading**: Mermaid.js (~300KB) is only loaded when diagrams are present on the page
- **No server overhead**: Rendering happens entirely in the browser
- **Responsive**: Diagrams scale to fit their container

## Troubleshooting

### Diagrams Not Rendering

1. Ensure CommonMark is enabled in Administration > Settings > General > Text formatting
2. Check browser console for JavaScript errors
3. Verify internet connectivity (CDN access required)

### Syntax Errors

If your diagram syntax is invalid, Mermaid displays an error message in place of the diagram. Check your syntax against the [Mermaid documentation](https://mermaid.js.org/syntax/flowchart.html).

## Related Resources

- [Mermaid.js Official Documentation](https://mermaid.js.org/)
- [Mermaid Live Editor](https://mermaid.live/) - Test diagrams before adding to Redmine
