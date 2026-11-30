---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "5rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      button:
        text: Download CV
        url: uploads/resume.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: stacked-peaks.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false

  - block: markdown
    id: research
    content:
      title: 'Research'
      subtitle: ''
      text: |-
        I search for and study massive black holes, primarily using multiwavelength, time-domain observations. A few threads running through my work:

        #### 🌀 Tidal disruption events across the spectrum
        When a star wanders too close to a massive black hole it is torn apart, producing a luminous flare. I use radio surveys like the **VLA Sky Survey (VLASS)** together with optical, infrared, and X-ray data to find TDEs that optical searches miss, and to measure the outflows and jets they launch.

        #### 🔭 Hidden and wandering black holes
        Transients that are offset from galaxy nuclei, or that occur in dwarf galaxies, point to black holes outside the usual places, including candidate intermediate-mass and wandering black holes. These are key tests of how massive black holes are seeded and grow.

        #### 📈 Black hole demographics
        Large, systematically selected samples let us turn individual flares into population statistics: TDE rates, luminosity functions, and what they imply for the local black hole mass function and for black hole binaries.
    design:
      columns: '1'

  - block: collection
    id: papers
    content:
      title: Featured Publications
      text: 'Selected first-author papers.'
      filters:
        folders:
          - publication
        featured_only: true
      count: 4
    design:
      view: article-grid
      columns: 2

  - block: collection
    content:
      title: Recent Publications
      text: ''
      filters:
        folders:
          - publication
        exclude_featured: false
      count: 8
      archive:
        enable: true
        text: See all publications
        link: publication/
    design:
      view: citation

  - block: collection
    id: talks
    content:
      title: Talks
      filters:
        folders:
          - event
      count: 5
    design:
      view: date-title-summary

  - block: markdown
    id: contact
    content:
      title: 'Contact'
      subtitle: ''
      text: |-
        The best way to reach me is by email: **jsomalwar [at] berkeley [dot] edu**. I'm always happy to hear from prospective collaborators and students interested in transients and black holes.
    design:
      columns: '1'

  # ---------------------------------------------------------------------
  # News: uncomment once you've added posts to `content/post/`, and
  # uncomment the News entry in `config/_default/menus.yaml`.
  # ---------------------------------------------------------------------
  # - block: collection
  #   id: news
  #   content:
  #     title: News
  #     page_type: post
  #     count: 5
  #   design:
  #     view: date-title-summary
---
