---
publish: true
aliases:
  - Homebrew
  - homebrew
  - Home Brew
  - home brew
  - Home brew
title: Rules Index
---

# Rules Index
```base
filters:
  and:
    - file.folder == this.file.folder
    - file.path != this.file.path
    - file.ext == "md"
views:
  - type: list
    name: Rules index
```
# Oddities Index
```base
filters:
  and:
    - file.path != this.file.path
    - file.ext == "md"
    - file.folder == "Rules/Oddities"
views:
  - type: list
    name: Oddities Index

```