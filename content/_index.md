---
title: 'Home'
date: 2023-10-24
type: landing
sections:
  - block: resume-biography
    content:
      # The user's folder name in content/authors/
      username: admin
    design:
      spacing:
        padding: [0, 0, 0, 0]
      biography:
        style: 'text-align: justify; font-size: 0.8em;'
  - block: collection
    id: publications
    content:
      title: Publications
      text: 'Recent research on feature learning and neural network interpretability.'
      filters:
        folders:
          - publication
      count: 0
    design:
      view: date-title-summary
      spacing:
        padding: ['3rem', 0, '3rem', 0]
  - block: collection
    content:
      filters:
        folders:
          - post
    design:
      spacing:
        padding: ['3rem', 0, '6rem', 0]
---
