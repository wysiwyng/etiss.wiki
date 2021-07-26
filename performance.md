# Performance statistics for commit 747f5888
JIT Engine | Status | Current MIPS | Best MIPS | at commit | diff to best
---|---|---|---|---|---
gcc | no change | 36.2183 | 37.2258 | e2d63cf2 | diffs[engine]:.4f
llvm | regressed since commit [61e24584](wysiwyng/etiss/commit/61e245848a6f7c45c2bbf92f00ccfe77d1fa94c2) | 33.6647 | 37.5965 | 08e0b5b9 | diffs[engine]:.4f
tcc | no change | 26.6161 | 29.1915 | 08e0b5b9 | diffs[engine]:.4f
