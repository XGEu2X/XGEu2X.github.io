---
layout: page
permalink: /people/
title: Awesome People
description: People I have worked with. This implies that they are Awesome!!
nav: true
nav_order: 4

# People I have worked with (co-authors from my Google Scholar profile, plus a few others).
# Fields:
#   name         Display name
#   affiliation  Current affiliation (as listed on their Scholar profile)
#   scholar      Their Google Scholar user id (the "user=" value in their profile URL)
#   homepage     Optional. Used for the link instead, when the person has no Scholar id here
#   photo        Optional. Photo URL, loaded directly from its site (nothing is stored
#                in this repo). Leave it out to show a generic icon instead.
# Sorted alphabetically by last name.
people:
  - name: Manuel Alejandro Espinosa García
    affiliation: Universidad Autónoma Metropolitana
    scholar: m6j4FMcAAAAJ
    photo: https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=m6j4FMcAAAAJ&citpid=1

  - name: Ana Paulina Figueroa
    affiliation: ITAM
    scholar: lzx-Wc4AAAAJ
    photo: https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=lzx-Wc4AAAAJ&citpid=17

  - name: Karina Mariela Figueroa Mora
    affiliation: Universidad Michoacana de San Nicolás de Hidalgo
    scholar: yXsKQQYAAAAJ
    photo: https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=yXsKQQYAAAAJ&citpid=3

  - name: Julián A. Fresán-Figueroa
    affiliation: Departamento de Matemáticas Aplicadas y Sistemas, UAM Cuajimalpa
    scholar: 967o-nYAAAAJ
    photo: https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=967o-nYAAAAJ&citpid=1

  - name: Leonardo Martínez-Sandoval
    affiliation: Facultad de Ciencias, UNAM
    scholar: hUjL-FwAAAAJ
    photo: https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=hUjL-FwAAAAJ&citpid=5

  - name: Déborah Oliveros Braniff
    affiliation: Instituto de Matemáticas, UNAM
    scholar: LhlOqrQAAAAJ
    photo: https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=LhlOqrQAAAAJ&citpid=1

  - name: Miguel Raggi
    affiliation: Escuela Nacional de Estudios Superiores, UNAM
    scholar: cAxL7ysAAAAJ
    # No Scholar photo; this one is from ResearchGate (it only loads without a referrer,
    # which the page already ensures with referrerpolicy="no-referrer").
    photo: https://i1.rgstatic.net/ii/profile.image/278882855997447-1443502262709_Q128/Miguel-Raggi.jpg

  - name: Edgardo Roldán-Pensado
    affiliation: Centro de Ciencias Matemáticas, UNAM
    scholar: SiOtSMMAAAAJ
    photo: https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=SiOtSMMAAAAJ&citpid=5

  - name: Antonio J. Torres
    affiliation: Department of Mathematics, Smith College
    homepage: https://antoniojth.github.io/
    photo: https://antoniojth.github.io/img/profile-photo.jpeg
---

<div class="row people-grid">
  {% for person in page.people %}
    {% if person.scholar %}
      {% assign scholar_url = 'https://scholar.google.com/citations?user=' | append: person.scholar %}
    {% else %}
      {% assign scholar_url = person.homepage %}
    {% endif %}
    <div class="col-sm-6 col-md-4 mb-4">
      <div class="card h-100 text-center person-card">
        <div class="card-body">
          <a href="{{ scholar_url }}" target="_blank" rel="noopener noreferrer">
            {% if person.photo %}
              <img
                class="person-photo rounded-circle z-depth-1"
                src="{{ person.photo }}"
                alt="{{ person.name }}"
                loading="lazy"
                referrerpolicy="no-referrer"
                onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
              >
              <span class="person-photo person-photo-placeholder rounded-circle z-depth-1" style="display: none"><i class="fa-solid fa-user"></i></span>
            {% else %}
              <span class="person-photo person-photo-placeholder rounded-circle z-depth-1"><i class="fa-solid fa-user"></i></span>
            {% endif %}
          </a>
          <h3 class="card-title person-name mt-3">{{ person.name }}</h3>
          <p class="person-affiliation">{{ person.affiliation }}</p>
          <a class="person-link" href="{{ scholar_url }}" target="_blank" rel="noopener noreferrer">
            {% if person.scholar %}<i class="ai ai-google-scholar"></i> Google Scholar{% else %}<i class="fa-solid fa-house"></i> Homepage{% endif %}
          </a>
        </div>
      </div>
    </div>
  {% endfor %}
</div>
