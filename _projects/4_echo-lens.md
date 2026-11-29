---
layout: page
title: "Echo Lens"
permalink: /projects/echo-lens/
importance: 4
featured: false
context: "Hackathon team · NASA Space Apps 2025"
summary: "NASA Space Apps Challenge 2025 team project: a Random Forest classifier for Kepler exoplanet candidates, served through a web app."
image: /assets/img/projects/echo-lens.jpg
tags: [Python, scikit-learn, Pandas, FastAPI, Kepler KOI]
github: "https://github.com/sun-kpokpo/exoplanet_hunt"
order: 4
---

<link rel="stylesheet" href="/assets/css/custom-theme.css"><div class="custom-site project-detail"><p class="eyebrow">Project 04 · Hackathon team · NASA Space Apps 2025</p><h1>Echo Lens</h1><p>NASA Space Apps Challenge 2025 team project: a Random Forest classifier for Kepler exoplanet candidates, served through a web app.</p><figure class="project-detail-media"><img src="{{ '/assets/img/projects/echo-lens.jpg' | relative_url }}" alt="Transit method: a planet dims its star as it passes in front of it"></figure><p>Built for the challenge "A World Away: Hunting for Exoplanets with AI". Participation only; no prize is claimed. The participation certificate is listed under Certifications.</p><ul><li>Data: NASA Kepler cumulative KOI table, 11 features (orbital period, planet radius, equilibrium temperature, insolation, stellar parameters), 80/20 stratified split.</li><li>Model: scikit-learn Random Forest with three classes (confirmed, candidate, false positive), 90.9% accuracy on 1,913 test objects.</li><li>App: FastAPI backend serving the trained model, HTML/CSS/JavaScript front end.</li></ul><div class="tag-list"><span class="tag">Python</span> <span class="tag">scikit-learn</span> <span class="tag">Pandas</span> <span class="tag">FastAPI</span> <span class="tag">Kepler KOI</span></div><a class="button" href="https://github.com/sun-kpokpo/exoplanet_hunt">GitHub ↗</a><nav class="project-detail-pager"><a class="button" href="/projects/">Back to projects</a>{% assign ordered_projects = site.projects | sort: "order" %}{% assign current_index = nil %}{% for candidate in ordered_projects %}{% if candidate.url == page.url %}{% assign current_index = forloop.index0 %}{% endif %}{% endfor %}{% if current_index != nil %}{% assign prev_index = current_index | minus: 1 %}{% assign next_index = current_index | plus: 1 %}{% if prev_index >= 0 %}{% assign prev_project = ordered_projects[prev_index] %}<a class="button" rel="prev" href="{{ prev_project.url | relative_url }}">← {{ prev_project.title }}</a>{% endif %}{% if next_index < ordered_projects.size %}{% assign next_project = ordered_projects[next_index] %}<a class="button" rel="next" href="{{ next_project.url | relative_url }}">{{ next_project.title }} →</a>{% endif %}{% endif %}</nav></div>
