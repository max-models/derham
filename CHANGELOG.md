# Changelog

## 0.4.0 — 2026-12-21

- Add per-connection `style` and `label-style` options to `\derhamconnect`, for example dotted, bent, or two-headed arrows and `description` labels.
- Add the `arrows` row option; `arrows=false` draws a row without horizontal operator arrows.
- Add `conforming-spaces` and `conforming-operators` to relabel the conforming row of `\derhambroken`.
- Use vector-calculus labels on the reference row of `\derhammapped` with `notation=vector`.
- Fix built-in subscripts, which were typeset as literal underscores.
- Fix errors for arrow labels that contain a comma or a bracket.

## 0.3.0 — 2026-10-12

- Allow cross-degree connections between named diagram rows.
- Support any positive dimension with generic or differential-form labels and dynamic indexed overrides.
- Add scoped diagram, arrow, font, and baseline styling.
- Add a paper-based visual regression gallery and CTAN archive configuration.
- Preserve custom row operator labels after later rows are declared.

## 0.2.0 — 2026-10-11

- Add named rows and connections through `derhamdiagram`, `\derhamrow`, and `\derhamconnect`.
- Render the original complex and commuting commands through the shared row and connection engine.
- Add mapped-domain and coefficient-space diagrams with independently configurable labels.
- Add configurable algebraic dual and broken-space layouts.
- Extend examples, manual, and regression tests across pdfLaTeX, LuaLaTeX, and XeLaTeX.

## 0.1.0 — 2026-10-11

- Add `\derhamcomplex`, `\derhamcommuting`, and `\derhamsetup`.
- Support dimensions 1–3, generic/forms/vector notation, discrete rows, custom labels, partial complexes, zero endpoints, and vertical map directions.
- Add manual, examples, regression tests, and CI configuration.
