---
layout: page
permalink: /publications/
title: publications
nav: true
nav_order: 2
scholar:
  group_by: type
  group_order: ascending
  type_order: [article, unpublished, patent]
  type_aliases:
    inproceedings: article
  type_names:
    article: Research Papers
    unpublished: Manuscripts
    patent: Patent Applications
  sort_by: year
  order: descending
---

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
