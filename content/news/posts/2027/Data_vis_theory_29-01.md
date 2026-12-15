---
# For trainings in Estonian language use template: training_et.html
template: training_en.html

# You may use full custom title here. If omitted, it will be generated from course name.
title: Data visualisation (theory) - 29.01.2027
hide:
  - toc

# Date of this blog post:
date: 2026-12-15
authors:
  - Diana

# These are used only for ELIXIR EE site categories, not the course keywords on TESS
categories:
  - charts
  - Data visualisation

# Fill in the course details:
course:
  name:  Data visualisation (theory)

  # Keep this in English (used in metadata)
  provider: University of Tartu, Institute of Computer Science
  # Specify duration in hours:
  hours: 3

  general:
    # If the course is open for registration, specify the sign-up form link here (otherwise, remove it):
    register: https://forms.gle/VekrcP1AqX8chz8e6

    # If the course is invite-only, specify the details (plain-text) here (otherwise, remove it):
    invite:

    # Specify audience in plain-text in the language of the template:
    audience: researchers, PhD students, students

    # Specify lecturers in plain-text in the language of the template:
    lecturers: Diana Pilvar

    # Specify "Key Topics" as a YAML list:
    topics:

    # Specify "Learning outcomes" as a YAML list:
    outcomes:
    - Select and justify appropriate chart types for different data types
    - Critique data visualisations to identify common design errors and propose improvements

  # Specify keywords (for metadata) as a YAML list:
  keywords:
    - Data visualisation
    - Data Visualization
    - data visualisation
    - Data visualization

  # Specify audience keywords (for metadata) as a YAML list:
  audience:
    - Researchers
    - Students
    - PhD students

  # Mostly don't need to change (needed for metadata). Find more values here:
  # https://www.ebi.ac.uk/ols4/ontologies/edam/classes/http%253A%252F%252Fedamontology.org%252Ftopic_0003?lang=en
  about:
    # "edam" indicates special ontology, other types not yet supported.
    - edam:
        # Specified as – code: label
        0092: Data visualisation

  # Optional "External resources" to be shown in TeSS under the course:
  # Multiple items can be added; for each item the title and the url are mandatory.
  externalResources:
    #- title:
    #  url:

  # Specify occurrences here:
  instances:
    - start: 2027-01-29T09:30:00
      end: 2027-01-29T12:30:00
      organisation: ELIXIR Estonia
      maximumAttendeeCapacity: 50
      instructors:
        - Diana Pilvar
      online: Zoom, link will be given a few days before the course.

      # or TLU (Narva mnt 25):
      # onsite:
      #   building: TLU
      #   room: A-123

      # or custom:
      # onsite:
      #   alternateName: Hotel ABC
      #   room: Lounge
      #   streetAddress: 123 Main Street
      #   addressLocality: City
      #   addressRegion: County
      #   addressCountry: Country
      #   postalCode: 12345
      #   latitude:
      #   longitude:

      # or online:
      # online: Zoom, link will be given a few days before the course.

# Finally, the course description in Markdown/HTML below (as many paragraphs as needed).
# Description will be rendered on web-page and also in TeSS JSON (as a string of HTML).
---

When researchers work with data, it often comes as raw tables that can feel like a puzzle, especially when the datasets are large. Data visualization helps make sense of it by pulling out the key insights and building a clear story around them. But speed shouldn't come at the expense of care. A poorly designed chart can confuse or even mislead its audience, so good visualization takes thought and care.

This course will teach you how to turn datasets into clear, meaningful stories while avoiding the design mistakes that lead to misinterpretation. __You'll learn which chart types work best for different kinds of data, practice with interactive exercises, discuss best practices, and analyze real-world examples.__

<!-- more -->

NB! This is a __theoretical interactive course with many examples and tips, group work and discussion. There is no hands-on chart creation.__

Instructor: Diana Pilvar has taught this course since 2023. She created it after seeing that many people struggle in hands-on courses because they lack the theory to choose the right chart. Her goal is to help participants build visualisations that tell their story clearly.

Feedback from previous courses:

* _good examples and wide perspective_
* _seeing how different visualizations can change how the data is interpreted_
* _The questions made me realise if I was integrating the information given. Resources given were good._
* _The course provided a good overview of various aspects of data visualization. It was a helpful review of the knowledge I already had. I liked the interactive part where we could test ourselves._
* _Some practical hints, examples and web sources were very informative. The fact, that the trainer didn't try to be official or authoritative, but friendly and "down-to-business" instead._