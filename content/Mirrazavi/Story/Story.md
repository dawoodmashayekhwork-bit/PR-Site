---
title:
  - ماجرا های حقوقی
order: "950"
---



```base
views:
  - type: cards
    name: Story
    filters:
      and:
        - file.inFolder("Mirrazavi/Story/")
        - order != "950"
    sort:
      - property: order
        direction: ASC

```
