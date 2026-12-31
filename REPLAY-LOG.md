# Replay log (clean VM, 2026-12-31)

| # | Problem | Fix | Result |
|---|---|---|---|
| 1 | magpie built before its dependencies | dependencies declared per PKGBUILD | built |
| 2 | magpie requirements not listed | added to magpie PKGBUILD | built |
| 3 | cmake, clang, other tools missing | makedepends | all built |
| 4 | power fix was an inline Python edit | loginctl-power.patch | applied and built; menu actions not yet confirmed |
| 5 | moving branches | all six pinned to commits | built |
| 6 | sddm without dinit service | install sddm sddm-dinit | session started from SDDM |
| 7 | tag v1.0.3 does not exist | pin commit fcb4aee (tag 1.0.3) | built |
