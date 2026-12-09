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
* **PhD, Computer Science and Engineering**, IIT Bombay, Jan 2022 – 2027 (expected)
  * Advisor: Prof. Bhaskaran Raman
  * Thesis area: improving the experience of VoIP calls over poor mobile networks through user awareness and control
* **M.Tech, Computer Science and Engineering**, NIT Karnataka, Surathkal, July 2019 – June 2021
* **B.Tech, Computer Science and Engineering**, NIT Nagaland, Aug 2014 – June 2018

Research experience
======
* **PhD research, Synergy Lab, IIT Bombay** (2022 – present)
  * Designed and built an end-to-end VoIP system (Android client, control server, data forwarder) with real-time delay/loss measurement, dynamic playout delay and retransmission over UDP
  * Ran controlled and in-the-wild user studies (more than 100 participants in total) comparing interface designs and commercial apps (WhatsApp, Microsoft Teams)
  * Collected and analysed mobile network measurements (loss and RTT), showing that packet loss on mobile networks is highly bursty

Skills
======
* **Research:** user study design, mixed methods, statistical analysis, expert reviews
* **Programming:** C, C++, Python, Java; Android (Java)
* **Engineering:** socket/UDP programming, real-time audio, Linux networking and traffic shaping (`tc`)
* **Tools:** Wireshark, Docker, Mininet

Teaching
======
**Teaching Assistant, IIT Bombay** (Jan 2022 – present)
* CS348 Computer Networks: Jul–Dec 2026, Jul–Dec 2025 (Prof. Bhaskaran Raman); Jul–Dec 2024 (Prof. Vinay Ribeiro)
* CS378 Computer Networks Lab: Jul–Dec 2026, Jul–Dec 2025 (Prof. Bhaskaran Raman); Jul–Dec 2024 (Prof. Vinay Ribeiro)
* CS699 Software Lab: Jan–May 2026 (Prof. Bhaskaran Raman)
* CS224M Computer Networks Minor: Jan–May 2025 (Prof. Bhaskaran Raman); Jul–Dec 2022 (Prof. Vinay Ribeiro)
* CS745 Principles of Data and System Security: Jan–May 2024 (Prof. Virendra Singh)
* CS224 Computer Networks: Jul–Dec 2023 (Prof. Vinay Ribeiro); Jan–May 2023 (Prof. Bhaskaran Raman)
* CS152/CS154 Abstractions and Paradigms for Programming: Jan–June 2022 (Prof. Rushikesh K. Joshi)

**Teaching Assistant, NIT Karnataka** (Jan – June 2021)
* CS111 C Programming Lab: May–June 2021
* CS255 Operating Systems: Jan–Apr 2021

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
