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
        I search for and study massive black holes using multiwavelength, time-domain observations. Current projects:

        #### ⚡ Real-time discovery in Rubin and ZTF
        I build and run pipelines that sift **10 million+ alerts a night** from the **Vera C. Rubin Observatory's Legacy Survey of Space and Time (LSST)** and the **Zwicky Transient Facility (ZTF)** for the rarest transients, especially those in the smallest host galaxies, then lead follow-up with facilities such as **Chandra** and **Gemini**.

        #### 🔭 Digging below the detection limit
        I'm leading a deep, stacked search of the ~20 TB ZTF image archive for disruptions by **intermediate-mass black holes** and other rare, slow, faint transients. Co-adding many epochs pushes below the single-image limit, and the search doubles as a methods pathfinder for Rubin/LSST.

        #### 🌌 What sets the disruption rate?
        As PI of a **JWST** program, I'm characterizing the host galaxy of a nearby TDE to learn which host properties, down to large-scale galactic structure, control how often stars are torn apart by the central black hole.

        #### 📈 Samples, selection effects, and demographics
        Systematically selected samples, built in my PhD from radio (VLASS) and optical (ZTF) searches, turn individual flares into population statistics: TDE rates, luminosity functions, and what they imply for black hole demographics. Highlights include the first radio-selected TDE samples and the first repeating partial TDE found in a systematic search.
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

  - block: markdown
    id: awards
    content:
      title: 'Honors & Awards'
      subtitle: ''
      text: |-
        - **Kavli Postdoctoral Fellowship**, KIPAC, Stanford University (2025)
        - **MultiRAPTOR Postdoctoral Fellowship**, UC Berkeley (2025)
        - **Garmire Scholar** (2024)
        - **Caltech Graduate Student Council Mentorship Award** (2023)
        - **Keck Institute for Space Studies (KISS) Affiliate** (2022)
        - **NSF Graduate Research Fellowship** (2021–2023)
        - **Allen G. Shenstone Prizes** for Academic and Research Excellence, Princeton University (2018, 2019)
        - **Bell-Burnell Award** (2018)
    design:
      columns: '1'

  - block: collection
    id: talks
    content:
      title: Talks & Outreach
      filters:
        folders:
          - event
      count: 6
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
