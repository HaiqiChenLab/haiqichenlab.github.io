---
title: "RGL - Publications"
layout: gridlay
excerpt: "RGL -- Publications."
---


# Publications

---

Here is a list of some representative publications. The full list can be found on [Google Scholar](https://scholar.google.com/citations?user=HoeBWvQAAAAJ&hl=en).

\#: corresponding author; \*: equal contribution. Lab members are highlighted in **bold**.

<div class="wrapper row3">
  <div id="container">
    <div class="full_width clear">
      <ol>
        {% for publication in site.data.publist %}
          <li style="padding-bottom: 1lh;">
            {{ publication.authors }}. "{{ publication.title }}." <i>{{ publication.journal }}</i>; {{ publication.date }}; PMID: {{ publication.pmid }}
          </li>
        {% endfor %}
      </ol>
    </div>
  </div>
</div>
