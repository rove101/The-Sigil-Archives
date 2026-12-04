---
publish: true
title: Items Index
---

# Items Index
```base
filters:
  and:
    - file.folder == this.file.folder
    - file.path != this.file.path
    - file.ext == "md"
views:
  - type: cards
    name: Items Index
    groupBy:
      property: rarity
      direction: ASC
    groupOrder:
      - Mundane
      - Common
      - Uncommon
      - Rare
      - Epic
      - Legendary
      - Mythic
    sort:
      - property: atlas-type
        direction: ASC

```