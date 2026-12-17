---
layout: page
title: projects
---

<section> 

<div class="box-overview" style="background-color: #EAEAEA; width:100%; box-shadow: -10px 10px #036C9A; margin-bottom:20px; padding:20px;">
<p align="center" style="margin-bottom:0em; margin-top:0em;">The broader goals of <b>ManyBabies</b> come together through collaborative projects. They can be <b><i>Main Projects</i></b>, <b><i>Spin-off Projects</i></b>, or <b><i>Secondary Analyses</i></b>.</p>

<div class="container">
<div class="row">
<div class="col-sm-2" align="center"></div>
<div class="col-sm-2" align="center">
<img src="/assets/img/mainprojects.png" alt="spin-off pinwheel icon" width="60" height="60" style="margin-top:15px;">
</div>
<div class="col-sm-8">
<details>
<summary style="margin-top:1.2em; font-size:1.2em"><b>Main Projects</b></summary>
<i>Address a question about infant development of key theoretical or methodological interest; main empirical projects are numbered sequentially (e.g., MB1, MB2)</i>
</details>
</div>
</div>

<div class="row">
<div class="col-sm-2" align="center"></div>
<div class="col-sm-2" align="center">
<img src="/assets/img/spinoff_icon.png" alt="spin-off pinwheel icon" width="60" height="60" style="margin-top:15px;">
</div>
<div class="col-sm-8">
<details>
<summary style="margin-top:1.2em; font-size:1.2em"><b>Spin-off Projects</b></summary>
<i>Build on the methods or data from the main projects, e.g., extending the study to a different population of infants (e.g., bilinguals; MB1B) or follow-up data collection (e.g., longitudinal correlation with CDIs; MB1L); identified with a letter following the main project abbreviation</i>
</details>
</div>
</div>

<div class="row">
<div class="col-sm-2" align="center"></div>
<div class="col-sm-2" align="center">
<img src="/assets/img/analysis.png" alt="analysis" width="60" height="60" style="margin-top:15px;">
</div>
<div class="col-sm-8">
<details>
<summary style="margin-top:1.2em; font-size:1.2em"><b>Secondary Analyses</b></summary>
<i>Conducted on publicly-available ManyBabies data; in some cases, may include additional data not collected as part of MB (e.g., if an individual lab investigates relationships between their lab’s MB data and other data collected by their lab)</i>
</details>
</div>
</div>

</div>
</div>
</section>

<hr>

<!-- LIST OF PROJECTS -->

<h2 style="margin-top:1.5em">Empirical projects</h2>

{% assign main_projects = site.data.airtable | where: "type", "Main" | where: "category", "Empirical" %}
{% for main in main_projects %} <!-- loop over main projects-->
<div class="container">
<div class="row">
<div class="col-sm-2 col-xs-6" align="center">
<a href="https://{{main.website }}"><img src="{{ main.logoPath }}" alt="{{ main.project}} logo" width="80" style="margin-top:4px; filter: drop-shadow(-4px 4px 2px #7F7F7F);"></a>
</div>
<div class="col-sm-10">
<h3 style="margin-top:0em;"><a href=" https://{{main.website }}">{{ main.project }}: {{ main.description }}</a></h3>
<i>{{ main.tagline }}</i><br>
<b>Status:</b> <code>{{ main.status }}</code><br>
</div>
</div>
</div>

{% assign spinoffs = site.data.airtable | where: "type", "Spin-off" | where: "mainProject", main.project %}
{% assign secondary = site.data.airtable | where: "type", "Secondary analysis" | where: "mainProject", main.project %}

{% if spinoffs.size > 0 or secondary.size > 0 %}
<div class="container">
<div class="row">
<div class="col-sm-2"></div>
<div class="col-sm-10">
<details>
<summary style="margin-top: 0.5em;"><code style="color: #fff; background-color:{{ main.color }}; font-size: 1em;
">View related projects</code></summary>

{% if spinoffs.size > 0 %}
<div class="container">
{% for spinoff in spinoffs %} <!-- loop over spinoff projects-->
<div class="row">
<div class="col-sm-2 col-xs-6" align="center">
<a href="https://{{ spinoff.website }}"><img src="{{ spinoff.logoPath }}" alt="{{ spinoff.project}} logo" width="45" align="right" style="margin-top:27px; filter: drop-shadow(-2px 2px 2px #7F7F7F);"></a>
</div>
<div class="col-sm-10">
<hr style="margin-top:0.8em; margin-bottom:0.3em;">
<h4 style="margin-top:0.5em; margin-bottom:0.1em;"><a href=" https://{{ spinoff.website }}">{{ spinoff.project }}</a>: {{ spinoff.description }}</h4>
<b>Status:</b> <code>{{ spinoff.status }}</code><br>
</div>
</div>
{% endfor %}
</div>
{% endif %}

{% if secondary.size > 0 %}
<div class="container">
{% for item in secondary %} <!-- loop over secondary projects-->
<div class="row">
<div class="col-sm-2 col-xs-6" align="center">
<a href="https://{{item.website }}"><img src="{{ item.logoPath }}" alt="{{ item.project}} logo" width="45" align="right" style="margin-top:27px; filter: drop-shadow(-2px 2px 2px #7F7F7F);"></a>
</div>
<div class="col-sm-10">
<hr style="margin-top:0.8em; margin-bottom:0.3em;">
<h4 style="margin-top:0.5em;margin-bottom:0.1em;"><a href=" https://{{item.website }}">{{ item.project }}</a>: {{ item.description }}</h4>
<b>Status:</b> <code>{{ item.status }}</code><br>
</div>
</div>
{% endfor %}
</div>
{% endif %}

</details>
</div>
</div>
</div>
{% endif %}

<hr>
{% endfor %}
<!-- end Empirical projects -->


<!-- Methodological projects-->
<h2 style="margin-top:1.5em">Methodological projects</h2>

{% assign main_projects = site.data.airtable | where: "type", "Main" | where: "category", "Methodological" %} 
{% for main in main_projects %} <!--- loop over main projects -->
<div class="container">
<div class="row">
<div class="col-sm-2 col-xs-6" align="center">
<a href="https://{{main.website }}"><img src="{{ main.logoPath }}" alt="{{ main.project}} logo" width="80" style="margin-top:4px; filter: drop-shadow(-4px 4px 2px #7F7F7F);"></a>
</div>
<div class="col-sm-10">
<h3 style="margin-top:0.1em;"><a href=" https://{{main.website }}">{{ main.project }}: {{ main.description }}</a></h3>
<i>{{ main.tagline }}</i><br>
<b>Status:</b> <code>{{ main.status }}</code><br>
</div>
</div> 
</div>

{% assign spinoffs = site.data.airtable | where: "type", "Spin-off" | where: "mainProject", main.project %}
{% assign secondary = site.data.airtable | where: "type", "Secondary analysis" | where: "mainProject", main.project %}

{% if spinoffs.size > 0 or secondary.size > 0 %}
<div class="container">
<div class="row">
<div class="col-sm-2"></div>
<div class="col-sm-10">
<details>
<summary style="margin-top: 0.5em;"><code style="color: #fff; background-color:{{ main.color }}; font-size: 1em;
">View related projects</code></summary>

{% if spinoffs.size > 0 %}
<div class="container">
{% for spinoff in spinoffs %} <!-- loop over spinoff projects-->
<div class="row">
<div class="col-sm-2 col-xs-6" align="center">
<a href="https://{{ spinoff.website }}"><img src="{{ spinoff.logoPath }}" alt="{{ spinoff.project}} logo" width="45" align="right" style="margin-top:27px; filter: drop-shadow(-2px 2px 2px #7F7F7F);"></a>
</div>
<div class="col-sm-10">
<hr style="margin-top:0.8em; margin-bottom:0.3em;">
<h4 style="margin-top:0.5em; margin-bottom:0.1em;"><a href=" https://{{ spinoff.website }}">{{ spinoff.project }}</a>: {{ spinoff.description }}</h4>
<b>Status:</b> <code>{{ spinoff.status }}</code><br>
</div>
</div>
{% endfor %}
</div>
{% endif %}

{% if secondary.size > 0 %}
<div class="container">
{% for item in secondary %} <!-- loop over secondary projects-->
<div class="row">
<div class="col-sm-2 col-xs-6" align="center">
<a href="https://{{item.website }}"><img src="{{ item.logoPath }}" alt="{{ item.project}} logo" width="45" align="right" style="margin-top:27px; filter: drop-shadow(-2px 2px 2px #7F7F7F);"></a>
</div>
<div class="col-sm-10">
<hr style="margin-top:0.8em; margin-bottom:0.3em;">
<h4 style="margin-top:0.5em;margin-bottom:0.1em;"><a href=" https://{{item.website }}">{{ item.project }}</a>: {{ item.description }}</h4>
<b>Status:</b> <code>{{ item.status }}</code><br>
</div>
</div>
{% endfor %}
</div>
{% endif %}

</details>
</div>
</div>
</div>
{% endif %}

<hr>
{% endfor %}
<!-- end Methodological projects -->


<!-- Affiliated projects -->
<h2 style="margin-top:1.5em">Affiliated projects</h2>

{% assign affiliated_projects = site.data.airtable | where: "category", "Affiliated"%} <!--- affiliated projects -->
{% for affiliate in affiliated_projects %} <!--- loop over affiliated projects -->
<div class="container">
<div class="row">
<div class="col-sm-2 col-xs-6" align="center">
<a href="https://{{affiliate.website }}" target="_blank"><img src="{{ affiliate.logoPath }}" alt="{{ affiliate.project}} logo" width="80" style="margin-top:4px; filter: drop-shadow(-4px 4px 2px #7F7F7F);"></a>
</div>
<div class="col-sm-10">
<h3 style="margin-top:0.1em;"><a href=" https://{{affiliate.website }}" target="_blank">{{ affiliate.project }}: {{ affiliate.description }}</a></h3>
<i>{{ affiliate.tagline }}</i><br>
<b>Go to the <a href="https://{{ affiliate.website }}" target="_blank">{{ affiliate.project }} website</a> for more info</b><br> 
</div>
</div> 
</div>
<hr>
{% endfor %}
<!-- end Affiliated projects -->


<h2 style="margin-top:1.5em">New Projects</h2>

If you are interested in leading a new **ManyBabies** project (either a main project or a spin-off that would involve data collection across multiple labs), please check the [**project proposal form**](https://docs.google.com/document/d/1kbnK2us2Svfcf7X4TAI5YUw3_duUNAQoYINTuuWr1Jw/edit) and/or contact the [**MB Governing Board**](mailto:govboard@manybabies.org).

<hr>

<h2 style="margin-top:1.5em">Get Involved</h2>

We encourage everyone who is interested in developmental research to [get involved](%7B%7Bsite.baseurl%7D%7D/get_involved/)! Access to infants/infant lab is **not** a prerequisite.