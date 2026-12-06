---
publish: true
aliases:
  - Homebrew
  - homebrew
  - Home Brew
  - home brew
  - Home brew
title: Oddities Index
---

# Oddities Index
```base
filters:
  and:
    - file.folder == this.file.folder
    - file.path != this.file.path
    - file.ext == "md"
views:
  - type: list
    name: Oddities Index
```