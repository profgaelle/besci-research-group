---
# Leave the homepage title empty to use the site title
title:
date: 2026-12-03
type: landing

sections:
  - block: hero
    content:
      title: |
        Behavioural Science & Creative Insights (BeSCI)
      image:
        filename: welcome.jpg
      text: |
        We study creative practice as a way of thinking and acting in the world.

        We ask how people begin and sustain creative practice, and what it gives them, especially when the future is uncertain. Our work draws on embodied and distributed (4E) cognition: thinking happens through the body, through materials and with other people, as well as in the head.

        We combine experimental psychology with practice-based methods, including lived experience and the knowledge of artists and makers.
  - block: markdown
    content:
      title: |
        Our Research
      subtitle: ''
      text: |
        **Creative practice and resilience**

        Whether creative practice helps people become more resilient in the face of uncertainty, and how that change can be seen in what they do. This is the focus of our [GRACE](project/grace/) project.

        **Thinking through making**

        How ideas form through hands, materials and surroundings in art-making and creative problem solving.

        **Creative empowerment**

        What helps people start creative practice and keep it going, and how to recognise that capacity.

        **Decisions under uncertainty**

        How people judge and decide when outcomes are unclear, from peer review to vaccination. This strand underpins our earlier work on health decisions and behaviour change.

        ### Current projects
          - GRACE: Gauging Resilience in the face of uncertAinty through Creative Engagement
          - Creative empowerment: what helps people start and sustain creative practice
          - The role of film in prosocial behaviour
          - Design, behaviour change and sustainable consumption (PhD, co-supervised with Design at Kingston School of Art)
          - Community-centred nature-based solutions for climate adaptation
          - The psychology of environmental choices
          - Decision-making in academic peer review
    design:
      columns: '1'
      background:
        image: 
          # filename: coders.jpg
          filters:
            brightness: 0
          parallax: true
          position: center
          size: cover
          text_color_light: true
      spacing:
        padding: ['20px', '0', '20px', '0']
      css_class: fullscreen
  
  - block: collection
    content:
      title: Latest News
      subtitle:
      text:
      count: 3
      filters:
        folders:
          - post
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
    design:
      view: compact
      columns: '1'
  
  # - block: markdown
  #   content:
  #     title:
  #     subtitle: ''
  #     text:
  #   design:
  #     columns: '1'
  #     background:
  #       image: 
  #         filename: coders.jpg
  #         filters:
  #           brightness: 1
  #         parallax: false
  #         position: center
  #         size: cover
  #         text_color_light: true
  #     spacing:
  #       padding: ['20px', '0', '20px', '0']
  #     css_class: fullscreen

  # - block: collection
  #   content:
  #     title: Latest Preprints
  #     text: ""
  #     count: 5
  #     filters:
  #       folders:
  #         - publication
  #       publication_type: 'article'
  #   design:
  #     view: citation
  #     columns: '1'

  # - block: markdown
  #   content:
  #     title:
  #     subtitle:
  #     text: |
  #       {{% cta cta_link="./people/" cta_text="Meet the team →" %}}
  #   design:
  #     columns: '1'
---
