---
layout: conference
title: Location and Accommodations
nav_parent: program.html
permalink: /location-and-accommodations/
description: Where Beyond the Noise meets on Carnegie Mellon's campus, May 24-25, 2027, how to get there and where to stay.
---

<section class="ContentSidebar">
  <div class="ContentSidebar__header flush">
    <h1>Location and Accommodations</h1>
    {%- include cmu/breadcrumbs.html %}
  </div>
  <div class="ContentSidebar__subnav flush">
{% include cmu/subnav.html %}
  </div>
  <div class="ContentSidebar__content flush">
    <div class="Common flush" markdown="1">

Beyond the Noise meets on Carnegie Mellon's campus in Pittsburgh's Oakland neighborhood, a short walk from hotels, restaurants and museums.
{: .text-intro}

<div class="cmu-Callout">
  <p class="cmu-label">Sample Content</p>
  <p>The venue, hotels, restaurants and distances on this page are examples for the layout. None of them is confirmed.</p>
</div>

## Location

<figure class="Image"><img src="{{ '/images/simmons-auditorium-900x600.jpg' | relative_url }}" width="900" height="600" alt="Simmons Auditorium set with rows of red chairs facing a screen."></figure>

Sessions are in Simmons Auditorium in the Tepper Quad, 4765 Forbes Avenue, Pittsburgh, PA 15213. For campus maps and directions, see CMU's [visitor information](https://www.cmu.edu/visit/visitor-information){: .external}.

## Getting Here

Pittsburgh International Airport is about 30 minutes from campus by car. The 28X Airport Flyer bus runs between the airport and Oakland.

The East Campus Garage, on Forbes Avenue near the Tepper Quad, has hourly visitor parking.

## Where to Stay

These hotels are a short trip from the venue. Each distance links to a map.

<div class="Table__stack" markdown="1">

| Hotel | Distance |
| --- | --- |
{% for h in site.data.hotels %}| {% if h.url %}<a class="external" href="{{ h.url }}">{{ h.name }}</a>{% else %}{{ h.name }}{% endif %} | <a class="external" href="https://www.google.com/maps/search/?api=1&amp;query={{ h.name | append: ', Pittsburgh, PA' | url_encode }}">{{ h.distance }}</a> |
{% endfor %}

</div>

## Where to Eat

- **Rohr Café:** coffee and lunch in the Tepper Quad, steps from the auditorium.
- **Cohon University Center:** several counters and Entropy, the convenience store, a five-minute walk across campus.
- **Craig Street:** sit-down restaurants and cafes, a 10-minute walk from campus.

To see which campus dining spots are open right now, check [CMUEats](https://cmueats.com/){: .external}.

</div>
  </div>
  <div class="ContentSidebar__sidebar flush">
{% include conference-days.html %}
  </div>
</section>
