---
layout: page
title: "Cardboard Hydraulic Arm"
permalink: /projects/hydraulic-arm/
importance: 6
featured: false
context: "Personal maker project"
summary: "Cardboard robotic arm moved by syringe hydraulics, with two end tools: a gripper and a scooping bucket."
image: /assets/img/projects/hydraulic.svg
tags: [Mechanical design, Hydraulics, Prototyping]
github: ""
demo: /assets/video/hydraulic-demo.mp4
preview: /assets/video/hydraulic-preview.mp4
order: 6
---

<link rel="stylesheet" href="/assets/css/custom-theme.css"><div class="custom-site project-detail"><p class="eyebrow">Project 06 · Personal maker project</p><h1>Cardboard Hydraulic Arm</h1><p>Cardboard robotic arm moved by syringe hydraulics, with two end tools: a gripper and a scooping bucket.</p><figure class="project-detail-media" id="demo"><video controls playsinline preload="metadata" poster="{{ '/assets/img/projects/hydraulic.svg' | relative_url }}"><source src="{{ '/assets/video/hydraulic-demo.mp4' | relative_url }}" type="video/mp4"></video></figure><ul><li>Actuation: pushing a control syringe sends water through a tube to its twin syringe on the arm, which moves the joint; pulling reverses the motion.</li><li>Motion: each arm segment and the end tool have their own syringe pair, operated by hand from a row of control syringes.</li><li>Tools: a two-jaw gripper to grab objects and a toothed bucket to scoop material, like an excavator.</li><li>Build: cardboard structure designed, cut and assembled by hand, with tubing routed along the arm.</li></ul><div class="tag-list"><span class="tag">Mechanical design</span> <span class="tag">Hydraulics</span> <span class="tag">Prototyping</span></div><nav class="project-detail-pager"><a class="button" href="/projects/">Back to projects</a>{% assign ordered_projects = site.projects | sort: "order" %}{% assign current_index = nil %}{% for candidate in ordered_projects %}{% if candidate.url == page.url %}{% assign current_index = forloop.index0 %}{% endif %}{% endfor %}{% if current_index != nil %}{% assign prev_index = current_index | minus: 1 %}{% assign next_index = current_index | plus: 1 %}{% if prev_index >= 0 %}{% assign prev_project = ordered_projects[prev_index] %}<a class="button" rel="prev" href="{{ prev_project.url | relative_url }}">← {{ prev_project.title }}</a>{% endif %}{% if next_index < ordered_projects.size %}{% assign next_project = ordered_projects[next_index] %}<a class="button" rel="next" href="{{ next_project.url | relative_url }}">{{ next_project.title }} →</a>{% endif %}{% endif %}</nav></div>
