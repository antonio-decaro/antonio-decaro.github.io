---
layout: page
permalink: /repositories/
title: Repositories
description: Open-source software I develop or contribute to.
nav: true
nav_order: 4
---

<div class="repositories row row-cols-1 row-cols-md-2">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo_card.liquid repo=repo %}
  {% endfor %}
</div>
