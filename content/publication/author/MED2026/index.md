---
title: 'From Pixels to Points to Attention: Deep Models for Online Robot Collision Detection'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Giacomo Golluccio
  - Daniele Di Vito
  - Gianluca Antonelli
  - Alessandro Marino

# Author notes (optional)
author_notes:
  - 'Equal contribution'

date: '2021-12-06T00:00:00Z'
doi: '10.1109/CoDIT58514.2023.10284456'

# Schedule page publish date (NOT publication's date).
publishDate: '2026-06-23T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: In *2026 234th Mediterranean Conference on Control and Automation*
publication_short: In *IEEE MED*

abstract: This work addresses the collision detection between robot structure and objects in cluttered environments using deep learning models with reduced computation time compared to geometric methods. Such task is crucial for re-planning and object grasping in scenarios with many items. In fact, although geometric approaches exist, they may not meet the strict time constraints that deep learning can satisfy. Thus, a classification approach is adopted using neural models that perform online collision detection from camera data, which contain information about the robot and the environment. In particular, starting from a scenario involving a redundant robot, namely the KINOVA Jaco2 7-DoFs arm, four different architectures are proposed and validated, ranging from convolutional to transformer models for depth images and 3D point clouds. A performance analysis is reported showing the remarkable low processing time with respect to geometric approaches. Furthermore, the influence of injected noise and data corruption is also analyzed to demonstrate the robustness of the approach.

# Summary. An optional shortened abstract.
summary: 

tags:
  - 

# Display this page in the Featured widget?
featured: true

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: 'https://ieeexplore.ieee.org/abstract/document/11598400'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: 'https://www.youtube.com/watch?v=eqxJ16iVA1o'

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects:
  - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: example
---