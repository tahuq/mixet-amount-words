# mixet-amount-words design notes

These design notes explain why mixet-amount-words keeps its amount words report sorted, small and free of runtime dependencies.

Goal: amount words for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A symbol like $ is shared by many currencies, so this case is handled explicitly.
