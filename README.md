<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1f6feb,100:0d1117&amp;height=130&amp;section=header" width="100%" alt="" />

# Jarrell Khoo

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=500&amp;size=15&amp;pause=1400&amp;color=58A6FF&amp;center=true&amp;vCenter=true&amp;width=560&amp;lines=systems+rust+%C2%B7+parsers+%C2%B7+symbolic+math;building+a+computer-algebra+engine;validation+rules+at+compile+time" alt="systems rust, parsers, symbolic math" />

<a href="https://crates.io/crates/symrust"><img src="https://img.shields.io/crates/v/symrust?style=flat-square&amp;label=symrust&amp;color=1f6feb&amp;labelColor=6e7681" alt="symrust on crates.io" /></a>
<a href="https://docs.rs/symrust"><img src="https://img.shields.io/docsrs/symrust?style=flat-square&amp;color=1f6feb&amp;labelColor=6e7681" alt="docs.rs" /></a>
<a href="https://github.com/kommade/symrust/actions"><img src="https://img.shields.io/github/actions/workflow/status/kommade/symrust/rust.yml?style=flat-square&amp;labelColor=6e7681" alt="CI" /></a>
<a href="https://crates.io/crates/rod_validation"><img src="https://img.shields.io/crates/v/rod_validation?style=flat-square&amp;label=rod&amp;color=1f6feb&amp;labelColor=6e7681" alt="rod on crates.io" /></a>

</div>

## What I'm building

`symrust` parses mathematical text into a shared expression tree, then does the algebra that usually gets left to paper — differentiation, a ten-technique integration engine, limits, polynomial roots, and symbolic linear algebra.

```text
  x^2 e^x ──▶ lexer ──▶ parser ──▶ Expr tree ──┬──▶ derivative ────────┐
  (text)                                        ├──▶ antiderivative ────┤
                                                ├──▶ limits ────────────┤──▶ exact result ──▶ LaTeX
                                                └──▶ linear algebra ────┘    Rat · Surd · Complex
```

```rust
use symrust::prelude::*;

let f = create_expr!("x^2 e^x").unwrap();
let antiderivative = f.get_antiderivative().unwrap();
// (x ^ 2) (e ^ x) - 2 x e ^ x + 2 e ^ x

let gaussian = create_expr!("e ^ (-(x ^ 2))").unwrap();
gaussian.integrate(Real::neg_infinity(), Real::infinity()).unwrap();
// sqrt(pi) — exact, not 1.7724538509055159
```

$$
\int_{-\infty}^{\infty} e^{-x^{2}}\,\mathrm{d}x \;=\; \sqrt{\pi}
$$

## Selected work

| Project | What it does | Stack |
| --- | --- | --- |
| [`symrust`](https://github.com/kommade/symrust) | Computer algebra engine — expression trees, integration, symbolic matrices, narrated REPL | Rust |
| [`rod`](https://github.com/kommade/rod) | Validation declared in the type: compile-time date bounds, nested paths, groups, JSON Schema export | Rust |
| [`nusmods-api`](https://github.com/kommade/nusmods-api) | Typed Python client for the NUSMods API — frozen dataclasses, caching, timetable parsing | Python |

## Activity

<div align="center">

<img height="165" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=kommade&amp;show_icons=true&amp;hide_border=true&amp;theme=transparent&amp;title_color=58a6ff&amp;text_color=8b949e&amp;icon_color=58a6ff&amp;rank_icon=github" />
<img height="165" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kommade&amp;layout=compact&amp;hide_border=true&amp;theme=transparent&amp;title_color=58a6ff&amp;text_color=8b949e&amp;langs_count=8" />

<img width="98%" alt="Contribution activity" src="https://github-readme-activity-graph.vercel.app/graph?username=kommade&amp;hide_border=true&amp;theme=github-compact&amp;bg_color=00000000&amp;color=8b949e&amp;line=58a6ff&amp;point=58a6ff&amp;area=true" />

</div>

## Toolbox

<img src="https://skillicons.dev/icons?i=rust,python,ts,react,nextjs,java,lua,postgres,redis,mongo,linux,vercel&amp;theme=dark&amp;perline=12" alt="stack" />

<div align="center">

<a href="https://www.linkedin.com/in/jarrell-khoo-ba582520a/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/kommade?tab=repositories"><img src="https://img.shields.io/badge/repositories-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="repositories" /></a>

</div>
