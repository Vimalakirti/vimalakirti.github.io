---
layout: page
permalink: /publications/
title: publications
heading: Publications
description:
nav: true
nav_order: 2
---

<div class="publications">
<p class="pub-section-note">His current research focuses on verifiable machine learning.</p>
{% bibliography -f papers -q @*[past!=true] %}
</div>

<div class="publications">
<h2 class="pub-section">Earlier publications</h2>
<p class="pub-section-note">Prior work on blockchain systems, graph learning, and social XR.</p>
{% bibliography -f papers -q @*[past=true] %}
</div>
