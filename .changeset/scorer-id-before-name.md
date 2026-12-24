---
'@mastra/core': patch
---

Fixed `getScorerById()` returning the wrong scorer when one scorer's name equals another scorer's ID. An exact ID match is now checked before any name match, so trace scoring runs and saves the scorer that was requested.
