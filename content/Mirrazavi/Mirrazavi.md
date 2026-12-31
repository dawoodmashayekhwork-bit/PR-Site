---
title: حقوق مهندسی
draft: false
image: "[[law.png]]"
tags:
  - حقوق_مهندسی
  - میررضوی
order: "4"
---
در این پروژه به بررسی آثار مهندس کامیار میررضوی میپردازم. 

```base
views:
  - type: cards
    name: view
    filters:
      and:
        - file.inFolder("Mirrazavi")
        - order > 899
        - order < 10000
        
    sort:
      - property: order
        direction: ASC
    direction: asc
    image: note.cover
    cardSize: 200

```