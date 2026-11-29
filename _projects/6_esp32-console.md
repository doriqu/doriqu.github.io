---
demo: /assets/video/console-demo-clean.mp4
preview: /assets/video/console-preview.mp4
layout: page
title: "9-Game ESP32 Console"
permalink: /projects/esp32-console/
importance: 6
featured: false
context: "Hackathon team · Arduino Days 2026"
summary: "Handheld ESP32 console with 9 games and AI opponents, built in 24 hours at Arduino Days 2026; 1st Prize."
image: /assets/img/projects/console-poster.jpg
tags: [ESP32, C++, Minimax, Game AI, State machine, EEPROM]
github: "https://github.com/Powellfgn17/ArduBoy"
order: 6
---

<link rel="stylesheet" href="/assets/css/custom-theme.css"><div class="custom-site project-detail"><p class="eyebrow">Project 06 · Hackathon team · Arduino Days 2026</p><h1>9-Game ESP32 Console</h1><p>Handheld game console built in 24 hours by team HEPHAESTUS at Arduino Days 2026, where it won 1st Prize.</p><figure class="project-detail-media" id="demo"><video controls playsinline preload="metadata" poster="{{ '/assets/img/projects/console-poster.jpg' | relative_url }}"><source src="{{ '/assets/video/console-demo-clean.mp4' | relative_url }}" type="video/mp4"></video></figure><ul><li>Hardware: ESP32 TTGO T-Display (240×135 TFT), six buttons, piezo buzzer, PWM backlight.</li><li>Games: Snake, Pong, Tic-Tac-Toe, Space Invaders, Dino Run, Tetris, Flag Quiz, Penalty Kick, Simon Says.</li><li>AI opponents: Minimax game-tree search for Tic-Tac-Toe (depth-weighted scores, so it plays perfectly and wins as fast as possible), a reactive ball-tracking AI for Pong with a capped paddle speed so it can be beaten, a goalkeeper that dives at random in Penalty Kick, and a quiz rival that answers right 70% of the time.</li><li>Software: about 4,000 lines of C++; each game derives from an abstract <code>Game</code> class (init, update, render), driven by a console state machine (menus, settings, playing, game over).</li><li>High scores saved in EEPROM, differential rendering (only changed pixels redrawn), and 105 national flags drawn procedurally instead of stored as bitmaps.</li></ul><p><a href="/awards/">Related award: 1st Prize, Arduino Days 2026 →</a></p><div class="tag-list"><span class="tag">ESP32</span> <span class="tag">C++</span> <span class="tag">Minimax</span> <span class="tag">Game AI</span> <span class="tag">State machine</span> <span class="tag">EEPROM</span></div><a class="button" href="https://github.com/Powellfgn17/ArduBoy">GitHub ↗</a><nav class="project-detail-pager"><a class="button" href="/projects/">Back to projects</a>{% assign ordered_projects = site.projects | sort: "order" %}{% assign current_index = nil %}{% for candidate in ordered_projects %}{% if candidate.url == page.url %}{% assign current_index = forloop.index0 %}{% endif %}{% endfor %}{% if current_index != nil %}{% assign prev_index = current_index | minus: 1 %}{% assign next_index = current_index | plus: 1 %}{% if prev_index >= 0 %}{% assign prev_project = ordered_projects[prev_index] %}<a class="button" rel="prev" href="{{ prev_project.url | relative_url }}">← {{ prev_project.title }}</a>{% endif %}{% if next_index < ordered_projects.size %}{% assign next_project = ordered_projects[next_index] %}<a class="button" rel="next" href="{{ next_project.url | relative_url }}">{{ next_project.title }} →</a>{% endif %}{% endif %}</nav></div>
