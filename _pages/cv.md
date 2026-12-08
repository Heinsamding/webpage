---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<a href="{{ site.baseurl }}/assets/cv.pdf" class="btn btn--primary">Download full CV (PDF)</a>

Looking for
======
Postdoctoral and faculty positions in HCI and mobile/networked systems, and industry roles (research scientist, UX researcher, software engineer) in communication, mobile and networked products. Available from mid-2027.

Education
======
* **PhD, Computer Science and Engineering**, IIT Bombay, 2022 – 2027 (expected)
  * Advisor: Prof. Bhaskaran Raman
  * Thesis area: improving the experience of VoIP calls over poor mobile networks through user awareness and control
* **M.Tech, Computer Science and Engineering**, NIT Karnataka, Surathkal, 2021
* **B.Tech, Computer Science and Engineering**, NIT Nagaland, 2018

Research experience
======
* **PhD research, Synergy Lab, IIT Bombay** (2022 – present)
  * Designed and built an end-to-end VoIP system (Android client, control server, data forwarder) with real-time delay/loss measurement, dynamic playout delay and retransmission over UDP
  * Ran controlled and in-the-wild user studies (more than 100 participants in total) comparing interface designs and commercial apps (WhatsApp, Microsoft Teams)
  * Built a mobile network measurement app that showed packet loss on mobile networks is highly bursty

Skills
======
* **Research:** user study design, mixed methods, statistical analysis, expert reviews
* **Engineering:** Android, Java, Python, C++, socket/UDP programming, real-time audio, Linux networking and traffic shaping (`tc`)

Teaching
======
* Teaching Assistant, Computer Networks Lab, IIT Bombay (Prof. Bhaskaran Raman)

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
