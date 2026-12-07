---
name: challenge-limit
description: "Check a claim that something is impossible or a limit is fixed. Use when someone says the library, OS, or API can't do X, or we're forced to work around Y."
---

# Challenge Limit

1. State the exact claim and who made it. Quote the docs, error, or person behind it, or own the assumption yourself.
2. Trace the behavior to the source line, spec clause, or physical constraint that enforces the limit. If the evidence only covers one layer, say which one.
3. Compare working within the current layer with changing a lower layer you can control. Name what each would cost and require.
4. Propose the smallest concrete experiment that would decide between them. Name what to measure and the threshold for go or no-go.

An API can lack custom vocabulary even when its decoder can favor a word. Check where the decoder ranks candidate words before ruling out a change there.

"The limit is real. Respect it." is a successful result when the evidence supports it.
