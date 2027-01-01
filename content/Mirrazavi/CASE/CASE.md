---
title:  پرونده های حقوقی 
draft: false
image: 
tags:
  - حقوق_مهندسی
  - میررضوی
order: "2000"
---

```base
views:
  - type: cards
    name: پرونده های حقوقی
    filters:
      and:
        - file.inFolder("Mirrazavi/CASE/")
        - order != "2000"
    sort:
      - property: order
        direction: DESC

```
