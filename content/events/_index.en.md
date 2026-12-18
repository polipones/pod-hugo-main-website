---
# Has to be in format <parent-site/current-site>, e.g. services/network (notice missing slash at the beginning)
# Will be displayed at top of the page as main heading
title: Events
# Has to be in format <parent-site/current-site>, e.g. services/network (notice missing slash at the beginning)
url: events
# https://en.wikipedia.org/wiki/Clean_URL#Slug
slug: events
# Defines sorting of pages in parent list
weight: 1

HidePublishDate: true

# Use directory html file for page visuals
layout: directory

serviceGroups:
    - id: active
      title: "Active events"
      level: 2
    - id: legacy
      title: Legacy events
      level: 2
# Note: Icon for each section is beign determined in each subsection's index.md (index.en.md) file - param "icon" with icon path within RUSTFS storage
---
To add our events to your calendar, import the [Pod-O-Lee events calendar](https://cloud.pod.cvut.cz/remote.php/dav/public-calendars/666q8eA7DaPq6K6e?export).

{{<rawhtml>}}

<iframe id="pod-events-calendar" loading="lazy" width="100%" allowfullscreen=true src="https://cloud.pod.cvut.cz/index.php/apps/calendar/embed/666q8eA7DaPq6K6e"></iframe>
{{</rawhtml>}}
