# Project Style Guide for agama

Our project utilizes:

- rust
- React
- TypeScript
- ruby 3.4
- kiwi for live medium
- bash for dracut

## General Coding Standards

* **Readability:** Code should be easy to understand for all team members.
* **Maintainability:** Code should be easy to modify and extend.
* **Consistency:** Adhering to a consistent style across all projects improves
  collaboration and reduces errors.
* **Performance:** While readability is paramount, code should be efficient.
* Follow upstream conventions unless stated differently
* Document properly why code do what it do.
* Prefer well tested code.
* Implement robust error boundaries and accessibility practices (a11y).
* Apply proper internationalization (i18n) techniques.

## TypeScript and React Best Practices

- Explicit typing with interfaces.
- Limit type assertions and unnecessary annotations.
- Prioritize hooks for state management and side effects.

## Rust Best Practices

- Avoid unwrap() and if it is used, it has to be explicitely documented why it cannot happen.
- asynchronous runtime is tokio, prefer its methods to avoid lockdowns.
- use unsafe code only for bindings to C libraries
