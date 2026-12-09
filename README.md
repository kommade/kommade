<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:0d1117&height=130&section=header" width="100%" alt="" />

# Jarrell Khoo

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&pause=1400&color=0969DA&center=true&vCenter=true&width=560&lines=systems+rust+%C2%B7+parsers+%C2%B7+symbolic+math;building+a+computer-algebra+engine;validation+rules+at+compile+time#gh-light-mode-only" alt="typing" />
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&pause=1400&color=58A6FF&center=true&vCenter=true&width=560&lines=systems+rust+%C2%B7+parsers+%C2%B7+symbolic+math;building+a+computer-algebra+engine;validation+rules+at+compile+time#gh-dark-mode-only" alt="typing" />

<a href="https://crates.io/crates/symrust"><img src="https://img.shields.io/crates/v/symrust?style=flat-square&label=symrust&color=1f6feb&labelColor=6e7681" alt="crates.io" /></a>
<a href="https://docs.rs/symrust"><img src="https://img.shields.io/docsrs/symrust?style=flat-square&color=1f6feb&labelColor=6e7681" alt="docs.rs" /></a>
<a href="https://github.com/kommade/symrust/actions"><img src="https://img.shields.io/github/actions/workflow/status/kommade/symrust/rust.yml?style=flat-square&labelColor=6e7681" alt="CI" /></a>
<a href="https://crates.io/crates/rod_validation"><img src="https://img.shields.io/crates/v/rod_validation?style=flat-square&label=rod&color=1f6feb&labelColor=6e7681" alt="rod" /></a>

</div>

## What I'm building

`symrust` parses mathematical text into a shared expression tree, then does the algebra that usually gets left to paper — differentiation, a ten-technique integration engine, limits, polynomial roots, and symbolic linear algebra.

```mermaid
flowchart LR
  T["x^2 e^x"] --> L[lexer] --> P[parser] --> E["Expr tree<br/>Arc-shared nodes"]
  E --> D[derivative]
  E --> A["antiderivative<br/>10 techniques"]
  E --> M[limits]
  E --> V["linear algebra<br/>LU · QR · SVD · eigen"]
  D --> R["exact result<br/>Rat · Surd · Complex"]
  A --> R
  M --> R
  V --> R
  R --> X[LaTeX export]
```

```rust
use symrust::prelude::*;

let f = create_expr!("x^2 e^x").unwrap();
let antiderivative = f.get_antiderivative().unwrap();
// (x ^ 2) (e ^ x) - 2 x e ^ x + 2 e ^ x

let gaussian = create_expr!("e ^ (-(x ^ 2))").unwrap();
gaussian.integrate(Real::neg_infinity(), Real::infinity()).unwrap();
// sqrt(pi)  — exact, not 1.7724538509055159
```

$$
\int_{-\infty}^{\infty} e^{-x^{2}}\,\mathrm{d}x \;=\; \sqrt{\pi}
$$

## Selected work

| | Project | What it does | Stack |
| --- | --- | --- | --- |
| ⚙ | [`symrust`](https://github.com/kommade/symrust) | Computer algebra engine — expression trees, integration, symbolic matrices, narrated REPL | Rust |
| 🧾 | [`rod`](https://github.com/kommade/rod) | Validation declared in the type: compile-time date bounds, nested paths, groups, JSON Schema export | Rust |
| 📚 | [`nusmods-api`](https://github.com/kommade/nusmods-api) | Typed Python client for the NUSMods API — frozen dataclasses, caching, timetable parsing | Python |

## Toolbox

<img src="https://skillicons.dev/icons?i=rust,python,ts,react,nextjs,java,lua,postgres,redis,mongo,linux,vercel&theme=dark&perline=12#gh-dark-mode-only" alt="stack" />
<img src="https://skillicons.dev/icons?i=rust,python,ts,react,nextjs,java,lua,postgres,redis,mongo,linux,vercel&theme=light&perline=12#gh-light-mode-only" alt="stack" />

<div align="center">

<a href="https://www.linkedin.com/in/jarrell-khoo-ba582520a/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/kommade?tab=repositories"><img src="https://img.shields.io/badge/repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="repositories" /></a>

</div>
