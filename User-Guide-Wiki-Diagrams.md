# Mermaid Diagrams

Create flowcharts, sequence diagrams, and more directly in wiki pages using Mermaid.

---

## Overview

Mermaid allows you to create diagrams using simple text syntax. The diagrams are rendered automatically.

![Mermaid Diagrams](images/wiki-mermaid-diagrams.png)

---

## Basic Syntax

Wrap your diagram code in a mermaid code block:

~~~
```mermaid
graph LR
    A[Start] --> B[Process]
    B --> C[End]
```
~~~

---

## Flowcharts

### Basic Flowchart

~~~
```mermaid
graph TD
    A[Start] --> B[Step 1]
    B --> C[Step 2]
    C --> D[End]
```
~~~

**Result:**

```mermaid
graph TD
    A[Start] --> B[Step 1]
    B --> C[Step 2]
    C --> D[End]
```

### Direction Options

| Syntax | Direction |
|--------|-----------|
| `graph TD` | Top to Down |
| `graph TB` | Top to Bottom (same as TD) |
| `graph LR` | Left to Right |
| `graph RL` | Right to Left |
| `graph BT` | Bottom to Top |

### Node Shapes

| Syntax | Shape |
|--------|-------|
| `A[Text]` | Rectangle |
| `A(Text)` | Rounded rectangle |
| `A{Text}` | Diamond (decision) |
| `A([Text])` | Stadium shape |
| `A[[Text]]` | Subroutine |
| `A[(Text)]` | Database |

### Decision Flowchart

~~~
```mermaid
graph TD
    A[Start] --> B{Is it valid?}
    B -->|Yes| C[Process]
    B -->|No| D[Error]
    C --> E[End]
    D --> E
```
~~~

---

## Sequence Diagrams

Show interactions between components:

~~~
```mermaid
sequenceDiagram
    participant U as User
    participant S as Server
    participant D as Database

    U->>S: Request data
    S->>D: Query
    D-->>S: Results
    S-->>U: Response
```
~~~

### Arrow Types

| Syntax | Description |
|--------|-------------|
| `->>` | Solid line, arrow |
| `-->>` | Dotted line, arrow |
| `--)` | Solid line, open arrow |
| `--x` | Dotted line, cross |

### Activation Boxes

~~~
```mermaid
sequenceDiagram
    U->>+S: Request
    S->>+D: Query
    D-->>-S: Result
    S-->>-U: Response
```
~~~

---

## Class Diagrams

Document class structures:

~~~
```mermaid
classDiagram
    class User {
        +String name
        +String email
        +login()
        +logout()
    }
    class Project {
        +String name
        +List issues
    }
    User --> Project : manages
```
~~~

---

## State Diagrams

Show state transitions:

~~~
```mermaid
stateDiagram-v2
    [*] --> New
    New --> InProgress
    InProgress --> Resolved
    Resolved --> Closed
    InProgress --> New : Rejected
    Closed --> [*]
```
~~~

---

## Gantt Charts

Create project timelines:

~~~
```mermaid
gantt
    title Project Timeline
    dateFormat YYYY-MM-DD

    section Planning
    Requirements    :a1, 2024-01-01, 7d
    Design          :a2, after a1, 5d

    section Development
    Implementation  :a3, after a2, 14d
    Testing         :a4, after a3, 7d
```
~~~

---

## Pie Charts

Visualize proportions:

~~~
```mermaid
pie title Issue Distribution
    "Bugs" : 45
    "Features" : 30
    "Tasks" : 25
```
~~~

---

## Subgraphs

Group related nodes:

~~~
```mermaid
graph TB
    subgraph Frontend
        A[Web App]
        B[Mobile App]
    end
    subgraph Backend
        C[API Server]
        D[Worker]
    end
    A --> C
    B --> C
    C --> D
```
~~~

---

## Styling

### Node Colors

~~~
```mermaid
graph LR
    A[Default] --> B[Styled]
    style B fill:#f9f,stroke:#333
```
~~~

### CSS Classes

~~~
```mermaid
graph LR
    A:::success --> B:::warning
    classDef success fill:#9f6
    classDef warning fill:#ff9
```
~~~

---

## Tips

| Tip | Description |
|-----|-------------|
| Keep it simple | Complex diagrams are hard to read |
| Use descriptive labels | Make diagrams self-explanatory |
| Choose the right type | Match diagram type to your content |
| Test in preview | Check rendering before saving |

---

## Diagram Types Summary

| Type | Use For |
|------|---------|
| **Flowchart** | Processes, workflows |
| **Sequence** | Interactions, API calls |
| **Class** | Object structures |
| **State** | Status transitions |
| **Gantt** | Timelines, schedules |
| **Pie** | Proportions, distributions |

---

## Next Steps

- [History & Versions](User-Guide-Wiki-History)
- [Back to Wiki Guide](User-Guide-Wiki)

---

[← Back to Wiki Guide](User-Guide-Wiki)
