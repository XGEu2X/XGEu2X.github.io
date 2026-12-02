---
layout: page
permalink: /repositories/
title: Repositories
description: Software related to my projects. If something is of your interest, I encourage you to contact me and talk about it.
nav: true
nav_order: 3
---

{% if site.data.repositories.github_users and site.data.repositories.github_users.size > 0 %}

## GitHub users

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

{% if site.data.repositories.github_repos %}

## GitHub Repositories

<div class="repo-cards">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo_card.liquid repo=repo %}
  {% endfor %}
</div>
{% endif %}
