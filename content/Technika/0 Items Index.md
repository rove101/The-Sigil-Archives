---
publish: true
title: Items Index
---

# Items Index
```base
filters:
  and:
    - file.ext == "md"
    - file.inFolder("0 GM stuff/Tables/Items")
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