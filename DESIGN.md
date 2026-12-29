# lireh design notes

These design notes explain why lireh keeps its amount diff report sorted, small and free of runtime dependencies.

Goal: amount diff for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Rounding rules (half-even vs half-up) change totals, so this case is handled explicitly.
