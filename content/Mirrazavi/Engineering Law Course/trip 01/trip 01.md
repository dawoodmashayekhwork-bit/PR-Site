---
title:  سفر اول
draft: false
image: 
tags:
  - حقوق_مهندسی
  - میررضوی
order: "900"
---
# سفر اول 

```base
views:
  - type: list
    name: view
    filters:
      and:
        - file.inFolder("Mirrazavi")
        - lesson < 23
    sort:
      - property: lesson
        direction: ASC
    direction: asc
    image: note.cover
    cardSize: 200
  - type: table
    name: View

```
