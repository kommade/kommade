# mermaid render test

## v1 plain
```mermaid
flowchart LR
  A["expr text"] --> B["parser"]
  B --> C["Expr tree"]
  C --> D["calculus"]
  C --> E["linear algebra"]
  D --> F["exact result"]
  E --> F
  F --> G["LaTeX"]
```

## v2 caret labels
```mermaid
flowchart LR
  T["x^2 e^x"] --> L["lexer"]
  L --> P["parser"]
  P --> E["Expr tree"]
  E --> D["derivative"]
  E --> A["antiderivative"]
  D --> R["exact result"]
  A --> R
```

## v3 graph TD short
```mermaid
graph TD
  A[text] --> B[parser]
  B --> C[tree]
```
