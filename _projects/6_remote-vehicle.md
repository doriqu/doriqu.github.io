---
layout: page
title: "Remote-Controlled Robot Vehicle"
permalink: /projects/remote-vehicle/
importance: 6
featured: false
context: "Personal maker project"
summary: "Arduino robot car driven from a smartphone over Bluetooth, with a servo-mounted ultrasonic sensor that checks the path before every move."
image: /assets/img/projects/vehicle.svg
tags: [Arduino, C++, Bluetooth HC-05, Ultrasonic sensor, Servo, Obstacle detection]
github: ""
demo: /assets/video/vehicle-demo.mp4
preview: /assets/video/vehicle-preview.mp4
order: 6
---

<link rel="stylesheet" href="/assets/css/custom-theme.css"><div class="custom-site project-detail"><p class="eyebrow">Project 06 · Personal maker project</p><h1>Remote-Controlled Robot Vehicle</h1><p>Arduino robot car driven from a smartphone over Bluetooth, with a servo-mounted ultrasonic sensor that checks the path before every move.</p><figure class="project-detail-media" id="demo"><video controls playsinline preload="metadata" poster="{{ '/assets/img/projects/vehicle.svg' | relative_url }}"><source src="{{ '/assets/video/vehicle-demo.mp4' | relative_url }}" type="video/mp4"></video></figure><ul><li>Control: a smartphone app sends direction commands to an HC-05 Bluetooth module on an Arduino Uno.</li><li>Safety: before each move, a servo turns the HC-SR04 ultrasonic sensor toward the requested direction; if an obstacle is detected, the command is refused.</li><li>Hardware: two-wheel drive chassis, battery pack, Arduino firmware in C++.</li></ul><div class="tag-list"><span class="tag">Arduino</span> <span class="tag">C++</span> <span class="tag">Bluetooth HC-05</span> <span class="tag">Ultrasonic sensor</span> <span class="tag">Servo</span> <span class="tag">Obstacle detection</span></div><nav class="project-detail-pager"><a class="button" href="/projects/">Back to projects</a>{% assign ordered_projects = site.projects | sort: "order" %}{% assign current_index = nil %}{% for candidate in ordered_projects %}{% if candidate.url == page.url %}{% assign current_index = forloop.index0 %}{% endif %}{% endfor %}{% if current_index != nil %}{% assign prev_index = current_index | minus: 1 %}{% assign next_index = current_index | plus: 1 %}{% if prev_index >= 0 %}{% assign prev_project = ordered_projects[prev_index] %}<a class="button" rel="prev" href="{{ prev_project.url | relative_url }}">← {{ prev_project.title }}</a>{% endif %}{% if next_index < ordered_projects.size %}{% assign next_project = ordered_projects[next_index] %}<a class="button" rel="next" href="{{ next_project.url | relative_url }}">{{ next_project.title }} →</a>{% endif %}{% endif %}</nav></div>
