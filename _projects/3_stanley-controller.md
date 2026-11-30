---
layout: page
title: "Path Tracking: Stanley Controller (MA64)"
permalink: /projects/stanley-controller/
importance: 3
featured: true
context: "Community contribution · In progress"
summary: "MA64 Robotics community project: testing the Stanley path-tracking controller for a mobile robot, in simulation."
image: /assets/img/projects/stanley.svg
tags: [ROS 2, Python, Path tracking, Simulation]
github: ""
order: 3
---

<link rel="stylesheet" href="/assets/css/custom-theme.css"><div class="custom-site project-detail"><p class="eyebrow">Project 03 · Community contribution · In progress</p><h1>Path Tracking: Stanley Controller (MA64)</h1><p>MA64 Robotics community project: testing the Stanley path-tracking controller for a mobile robot, in simulation.</p><figure class="project-detail-media"><img src="{{ '/assets/img/projects/stanley.svg' | relative_url }}" alt="Stanley path-tracking controller"></figure><p>The Stanley controller steers the robot along a reference path by correcting two errors at once: the heading error and the cross-track error (the lateral distance to the path).</p><h2>Testing</h2><ul><li>My part: testing the controller in simulation.</li><li>Result so far: the robot follows the path, then starts to oscillate around it and eventually loses it.</li><li>Next step: find the source of the oscillation and fix it.</li></ul><div class="tag-list"><span class="tag">ROS 2</span> <span class="tag">Python</span> <span class="tag">Path tracking</span> <span class="tag">Simulation</span></div><nav class="project-detail-pager"><a class="button" href="/projects/">Back to projects</a>{% assign ordered_projects = site.projects | sort: "order" %}{% assign current_index = nil %}{% for candidate in ordered_projects %}{% if candidate.url == page.url %}{% assign current_index = forloop.index0 %}{% endif %}{% endfor %}{% if current_index != nil %}{% assign prev_index = current_index | minus: 1 %}{% assign next_index = current_index | plus: 1 %}{% if prev_index >= 0 %}{% assign prev_project = ordered_projects[prev_index] %}<a class="button" rel="prev" href="{{ prev_project.url | relative_url }}">← {{ prev_project.title }}</a>{% endif %}{% if next_index < ordered_projects.size %}{% assign next_project = ordered_projects[next_index] %}<a class="button" rel="next" href="{{ next_project.url | relative_url }}">{{ next_project.title }} →</a>{% endif %}{% endif %}</nav></div>
