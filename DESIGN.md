# dohos design notes

These design notes explain why dohos keeps its unc diff report sorted, small and free of runtime dependencies.

Goal: unc diff for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Windows accepts both slashes but some APIs only one, so this case is handled explicitly.
